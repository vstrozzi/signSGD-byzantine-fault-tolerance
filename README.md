# signSGD with Majority Vote is Communication Efficient and Fault Tolerant


This repository contains the implementation and report of the paper on **signSGD with Majority Vote**, demonstrating its communication efficiency and Byzantine fault tolerance properties in distributed machine learning.

Our work can be found either on the repository or in the paper [On the Byzantine Fault Tolerance of signSGD with Majority Vote](https://arxiv.org/abs/2502.1917).

By Virgilio Strozzi, Emanuele Mengoli, Luzius Mull and  El Mahdi El Mhamdi (2024, École polytechnique).

![Teaser](signSGD_theorem_final.png)


# Abstract

This paper investigates the Byzantine fault tolerance properties of signSGD with majority vote in distributed optimization settings. SignSGD is a communication-efficient variant of stochastic gradient descent that transmits only the signs of gradients rather than their full values, significantly reducing communication overhead in distributed machine learning.  By incorporating a majority vote mechanism, the algorithm becomes robust to Byzantine failures, where malicious or faulty workers may send arbitrary incorrect information.  We analyze the convergence guarantees and fault tolerance capabilities of this approach, demonstrating both theoretical and empirical evidence of its effectiveness in the presence of Byzantine adversaries.

## Test Examples

![Teaser](signSGD_toy_results.png)

To test any of the examples, please run the code in the provided Jupyter notebooks:

- **signSGD_toy.ipynb**:  Toy example demonstrating signSGD with majority vote on a simple optimization problem
- **signSGD_MNIST.ipynb**: Full implementation on MNIST dataset showing communication efficiency and Byzantine fault tolerance

These notebooks should provide all the necessary information on the implementation and experimental validation of signSGD with majority vote. 
