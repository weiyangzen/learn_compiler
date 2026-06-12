# Research: sources/linux/include/soc/tegra/common.h

## Purpose

This header provides small common Tegra SoC helpers used by device drivers: a Tegra platform detector and managed initialization of core-device OPP tables.

## Important APIs/data structures

- `struct tegra_core_opp_params`: parameter block for core OPP initialization; currently contains `init_state` to request pre-initialization of device OPP state.
- `soc_is_tegra()`: reports whether the running system is Tegra when `CONFIG_ARCH_TEGRA` is enabled.
- `devm_tegra_core_dev_init_opp_table()`: managed helper for Tegra core OPP setup.
- `devm_tegra_core_dev_init_opp_table_common()`: convenience inline that sets `init_state = true` and treats `-ENODEV` as a non-fatal absence of Tegra OPP support.

## Control flow

A driver can call `devm_tegra_core_dev_init_opp_table_common(dev)` during probe. The inline helper builds a zeroed `tegra_core_opp_params`, enables initial-state setup, calls the arch-provided implementation, returns real errors, and converts `-ENODEV` into success so generic drivers can run on non-Tegra or unsupported configurations.

## Dependencies

The header depends on Linux errno and type definitions, plus `struct device`. Its functional declarations are gated by `CONFIG_ARCH_TEGRA`; otherwise it provides stubs returning `false` or `-ENODEV`.

## Integration points

Tegra platform drivers use this helper before enabling clocks, regulators, or interconnect paths that depend on core OPP tables. Generic drivers shared with non-Tegra platforms can include it without forcing Tegra build dependencies because of the inline stubs.

## Risks

The convenience helper intentionally ignores `-ENODEV`, so callers that require OPP support must call the lower-level API and check the result themselves. Future additions to `struct tegra_core_opp_params` need conservative zero defaults because existing callers use aggregate zero-initialization.

## Test/build signals

Build signals include successful compilation with and without `CONFIG_ARCH_TEGRA`. Runtime signals include clean driver probe on non-Tegra systems, successful OPP table initialization on Tegra, and propagation of non-`-ENODEV` errors from the managed OPP setup path.
