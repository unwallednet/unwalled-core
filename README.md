# Unwalled

[![License](https://img.shields.io/badge/license-Apache-green.svg)](LICENSE)
[![Lint+Test](https://github.com/aptos-labs/aptos-core/actions/workflows/lint-test.yaml/badge.svg)](https://github.com/aptos-labs/aptos-core/actions/workflows/lint-test.yaml)
[![codecov](https://codecov.io/gh/aptos-labs/aptos-core/branch/main/graph/badge.svg?token=X01RKXSGDE)](https://codecov.io/gh/aptos-labs/aptos-core)
[![Discord chat](https://img.shields.io/discord/945856774056083548?style=flat-square)](https://discord.gg/aptosnetwork)

Unwalled is an Aptos based layer 1 decentralized, permissionless ad-tech blockchain built to support next-generation open standards for the digital advertising industry. 

This respository serves as the foundational technical prototype for creating the Unwalled distributed advertising system based on the [published manifesto](https://unwalled.net/) utilizing a fork of the Aptos protocol blockchain. This will include issuing a native utility token, XUW (Unwalled International Currency). We look forward to the upcoming Devnet, Testnet, and Mainnet Genesis Ceremonies as we bring this bold vision to market.

# Tokenomics

The reason for the fork is we need all the features of Aptos (low latency to parallelized finalization, high throughput) but we also need the transaction cost to be incredibly small since the blockchain won't be moving high value financial transactions it will be focused on micro transactions only. As part of this effort and to recognize and reward the outstanding achievements of the Aptos Labs project, including it's team and loyal supporters, there will be two seasons of distributions upon the successful launch of Unwalled mainnet allowing holders of the Aptos Coin (APT) to receive a portion of the initial distribution of Unwalled Coin facilitated through an opt-in mechanism. This will not be a 1:1 airdrop and it will involve time bound distributions requiring a user to authenticate on both corresponding mainnet chainIds prior to the to be designated cutoff. At distribution time if the originating Aptos account APT balance is not present it will be disqualified from the reward.

# Why Aptos?

In terms of technical design many methods were considered during early prototypes/proof-of-concepts including building from scratch and forking existing chains. The Cosmos SDK and Polkadot Substrate models were studied extensively along with the benefits and ecosystems around Golang, Rust, Solidity and Move. In order to maximize leverage on advancing the project this repository provides our precise technical direction. These decisions carefully considered the shortcomings of earlier technology solutions and has translated the strategic vision for the project into an actionable engineering plan, beginning with the launch of a public Devnet to maximize agility with the minimum risk possible. The fork will utilize its own native XUW currency, validator set, and on-chain economy, setting the stage for the development of a radically transparent and efficient ad-tech ecosystem.

## Getting Started

* [Unwalled Manifesto](https://unwalled.net/)
* Follow us on [Twitter](https://twitter.com/unwallednet).

## Contributing

You can learn more about contributing to the Aptos project directly by reading their [Contribution Guide](https://github.com/aptos-labs/aptos-core/blob/main/CONTRIBUTING.md) and by viewing the [Code of Conduct](https://github.com/aptos-labs/aptos-core/blob/main/CODE_OF_CONDUCT.md).

Unwalled Core inherits Aptos Core's license under [Apache 2.0](https://github.com/aptos-labs/aptos-core/blob/main/LICENSE).
