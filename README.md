# KygekPotionDisabler

[![Build](https://github.com/thebigcrafter/KygekPotionDisabler/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/thebigcrafter/KygekPotionDisabler/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/thebigcrafter/KygekPotionDisabler)](https://github.com/thebigcrafter/KygekPotionDisabler/releases)
[![Downloads](https://img.shields.io/github/downloads/thebigcrafter/KygekPotionDisabler/total)](https://github.com/thebigcrafter/KygekPotionDisabler/releases)
[![License](https://img.shields.io/github/license/thebigcrafter/KygekPotionDisabler)](LICENSE)
[![Discord](https://img.shields.io/discord/1087729577004122112?label=Discord&color=5865F2&logo=discord)](https://discord.gg/PykBfE2TZ9)

> [!IMPORTANT]
> Since version `1.0.1`, thebigcrafter's KygekPotionDisabler plugin is tailored mainly to work with the [Axolotl-PM](https://github.com/axolotl-pm/PocketMine-MP) server software. Plugin support on other post-PMMP forks are not guaranteed nor endorsed by thebigcrafter; if you would like to expand support into other post-PMMP forks, consider forking the [*`PM5-PMMP`*](https://github.com/thebigcrafter/KygekPotionDisabler/tree/pm5-pmmp) branch (which will bring you back to the original PMMP 5 version) into a new repository.

## Requirements

- PHP 8.4.
- Axolotl-PM API 5.0.0 minimum, with compatibility checked through PocketMine-MP release 5.52.0.

# 📖 About

Unregisters and disables default PocketMine-MP regular and splash potion items.

# ⚠️ Notice

This plugin is not planned to be released on Poggit. This plugin is also still in BETA.

# 🛠️ Development

Install the locked development dependencies and run the repository checks:

```shell
composer install
composer run analyse
```

The GitHub Actions build workflow uses [DevTools](https://github.com/AxolotlBucketLabs/DevTools) to build and validate the plugin PHAR. Its required dependency and workflow inputs remain in the workflow, while DevTools uses the maintained latest channel.

Before using a build on a server, verify creative inventory contents, potion
crafting, `/give` handling and chest loading in an isolated API 5 test server.
Do not test by changing a production world or its plugin data.

The `1.0.2` release also fixes chest NBT loading for the current API 5 item
format while preserving the existing potion filtering behavior.

# ⚖️ License

Licensed under the [GNU General Public License v3.0 license](https://github.com/thebigcrafter/KygekPotionDisabler#GPL-3.0-1).
