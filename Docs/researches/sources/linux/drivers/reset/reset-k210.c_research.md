# Research: sources/linux/drivers/reset/reset-k210.c

## Purpose
This file implements the Canaan Kendryte K210 peripheral reset controller.

## Important APIs/data structures
`struct k210_rst` stores a syscon regmap and `reset_controller_dev`. `K210_RST_MASK` defines valid reset bits. `k210_rst_ops` supports assert, deassert, reset, status, and custom xlate.

## Control flow
Probe obtains the parent syscon regmap, exposes resets up to `fls(K210_RST_MASK)`, installs `k210_rst_xlate()`, and registers the provider. Translation rejects bits outside `K210_RST_MASK`. Reset asserts then deasserts the selected bit.

## Dependencies
The driver depends on OF, `MFD_SYSCON`, regmap, platform bus, and reset-controller APIs.

## Integration points
The OF compatible is `canaan,k210-rst`. Kconfig `RESET_K210` selects `MFD_SYSCON` and defaults on `SOC_CANAAN_K210`.

## Risks
The regmap is taken from the parent node, so device-tree hierarchy is part of the ABI. Unsupported reset IDs are rejected only by custom translation.

## Test/build signals
Built by `CONFIG_RESET_K210`. Probe success requires a parent syscon node and valid reset specifiers within `K210_RST_MASK`.
