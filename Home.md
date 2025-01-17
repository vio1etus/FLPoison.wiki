## For Users

For people who just want to run and use it.

### Getting Started

### Installation

Generally, there are no specific version requirements for the package. The following packages are required:

```python
conda install pytorch==2.1.2 torchvision==0.16.2 pytorch-cuda=12.1 -c pytorch -c nvidia
pip install pyyaml matplotlib scipy scikit-learn hdbscan rarfile unrar # use pip when conda environment is activated
```

For your reference, Python 3.6+, and PyTorch 1.13.0–2.2 have been tested on Linux. We also provide a `requirements.txt` file in the GitHub repository, exported with conda, listing the specific package versions used in this project's development, in case you need it,

```sh
pip install -r requirements.txt # Use pip when the conda environment is activated
```

Note that for the `unrar` package, you may need to install it in your system, if the error comes for EdgeCase backdoor attack, for example,

```sh
sudo apt install unrar # for Ubuntu
sudo brew install unrar # for macOS
```

## Recommended Hardware

CPU-intensive, GPU memory-intensive and FP32 operation-heavy hardware configurations are recommended for the benchmark experiment. Specifically, a machine with a total CPU configuration of 16+ cores (e.g., Intel Xeon(R) Gold 6226R, Platinum 8352V, 8377C, AMD EPYC 7T83), 60GB+ memory, and GPUs with 24GB+ memory each with good FP32 performance (e.g., NVIDIA 3090, A40, 4090, L20, L40s, L40) is ideal. These configurations ensure the experiment runs efficiently on a single machine.

### Simple Usage

The `./configs` folder contains several configuration files, such as `FedSGD_MNIST_config.yaml` and `FedSGD_CIFAR10_config.yaml`. The differences between these files may include: 1) dataset, 2) model, 3) learning rate and optimizer, 4) batch size, and 5) attack or defense configurations, which may need to be adjusted based on the dataset, model, and other factors. You can modify these files to customize the parameters for your experiments.

For example, you want to run FedSGD on MNIST dataset, lenet model,

1. Run a specific attack or defense

    Specify the attack and defense method in the corresponding configuration file. Note that the corresponding attack or defense parameters in `attacks` or `defenses` will be used if `attack_params` or `defense_params` is not specified.

    ```yaml
    attack: IPM
    attack_params: # Parameters for attacks
        scaling_factor: 0.5 # 0.5, 100
    defense: Mean
    ```

    Then run the following command:

    ```sh
    python main.py -config=./configs/FedSGD_MNIST_config.yaml
    ```

2. Override with command line arguments for flexibility,

    You can override all parameters in the configuration file with command line arguments. Note that for the attack or defense parameters, you need to override the whole parameter of that attack, rather than part of the parameters.

    ```sh
    python main.py -config=./configs/FedSGD_MNIST_config.yaml -attack_params="{'scaling_factor': 0.5}"
    ```

    Specifically, if you only override attack or defense, and don't override their attack or defense parameters, the default parameters in the configuration file will be used.

    ```sh
    python main.py -config=./configs/FedSGD_MNIST_config.yaml -attack=MinSum
    ```

    The above command will use the default parameters of `MinSum` attack in `FedSGD_MNIST_config.yaml`. Besides, you can also override other parameters with `-model` for the model, `-data` for the dataset, `-num_clients` for number of client, `-num_adv` for the number of adversary, `-bs` for batch size, `-lr` for learning rate, `lr_scheduler`, etc.

3. To run the benchmark experiment with one thread and process, `-b` option can be used:

    ```sh
    python main.py -config=./configs/FedSGD_MNIST_config.yaml -b=True
    ```

4. To run the experiment with multiple one parallelly, `batchrun.py` can be utilized, For instance:

    ```sh
    python batchrun.py -algorithms FedSGD -data MNIST -model lenet -distributions non-iid -attacks MinMax MinSum -defenses Krum Median -gidx 1 -maxp 3
    ```

    The above command will train LeNet-5 on MNIST with non-IID data partition on the FedSGD algorithms, and iteratively run MinMax, MinSum with Krum and Median (4 experiments in total), using GPU index 1 with 3 parallel processes. It will use the default training, attack, and defense settings in the corresponding dataset and model configuration file `{FL algorithm}_{dataset}_config.yaml`

### Parameters setting

A flexible and fully configurable parameter management system is provided in this project. Specifically, two kinds of parameters passing methods, command line options and configuration files, are supported:

1. Command Line Options

    There are two usage for command line options. You can use command line options (1) to run the program, (2) to override the default parameters in the configuration files.

2. Configuration files

    [YAML format](https://yaml.org/spec/1.2.2/) is used for parameters storage.

    The parameters should be stored in the `configs` folder in the form of `.yaml` files. We provide two types of configuration: dataset configuration (`dataset_config.yaml`) and experiment configuration (`{FL algorithm}_{dataset}_config.yaml`). You can modify these files to customize the parameters for your experiments.

    - `./config/dataset_config.yaml` is the default dataset configuration. Normally, you don't need to modify this file, unless you want to add a new dataset.

    - `./config/FedSGD_MNIST_config.yaml` is for the FedSGD algorithm on MNIST dataset. You can modify the parameters in this file, and customize the attacks or defenses experiment parameters for this setting. There are other configuration files for different FL algorithms and datasets, like `FedSGD_CIFAR10_config.yaml`, `FedSGD_CINIC10_config.yaml`, etc.

## Key points when using FLPoison

1. attacke inheritance, DPBase should before Client., `class A(DPBase, Client)`. Because we need A to use the DPBase.client_test() method by inheritance.

<!-- 2. attack strategies: ['single-shot', 'fixed-frequency','continuous'] are implemented in BadNets, DBA, FabelFlipping, ModelReplacement, Neurotoxin, and 'continuous' by default
adversarial_obj: ["targeted", "all2all", "all2one"] are implemented in data poisoning attacks, and 'targeted' by default -->

## For Developers

For people who want to develop something based on it.

Check out [documentation](./Documentation) for further development.

<!-- ### How to add a new attack

### How to add a new data poisoning (targeted) attack?

### How to add a new model poisoning (untargeted) attack?

1. Create a new attack class in the `modelpoisoner` folder that inherits from `MPoisonerBase` in `mpoisonerbase.py`, which is the base class for all model poisoning attacks.
2. Study the procedures and methods of `MPoisonerBase` to facilitate the implementation of the new attack class
3. Normally, you only need to rewrite the `omniscient_attack` or `non_omniscient_attack` method in the new attack class to implement the new attack. If your new attack needs to manipulate the local training process, you can rewrite the `perform_training` method if needed.

### How to add a new defense

1. Create a new defense class in `aggregator` folder that inherits from `MeanBase` in `meanbase.py`, which is the base class for all defenses using mean aggregation method.
2. Study the procedures and methods of `MeanBase` to facilitate the implementation of the new defense class
3. Normally, you only need to rewrite the `aggregation` method in the new defense class to implement the new defense. If your new defense needs some auxiliary information, you can add functions in the `__init__` method or rewrite`collect_weights` method if needed.

### How to add a new dataset

### How to add a new model -->
