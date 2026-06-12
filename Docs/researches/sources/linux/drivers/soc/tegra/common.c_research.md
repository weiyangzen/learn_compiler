# Research: sources/linux/drivers/soc/tegra/common.c

## Purpose
This file provides common Tegra SoC helper functionality. It identifies legacy Tegra machines and initializes OPP tables for Tegra core devices with process/speedo hardware filtering and optional initial voltage-state synchronization.

## Important APIs and Data Structures
`soc_is_tegra()` returns whether the current machine matches a list of Tegra compatibles. `devm_tegra_core_dev_init_opp_table()` is exported and accepts `struct tegra_core_opp_params`. Internal helper `tegra_core_dev_init_opp_state()` obtains the device clock, reads its current rate, temporarily enables runtime PM if needed, and calls `dev_pm_opp_set_rate()` to initialize the GENPD performance vote.

## Control Flow
The OPP initializer creates a `dev_pm_opp_config` with a dummy clock-name list. For Tegra20 it derives `supported_hw` from `tegra_sku_info.soc_process_id`; for Tegra30 and Tegra114 it derives it from `soc_speedo_id`. It installs the OPP config, returns `-ENODEV` for SoCs without supported-hardware filtering, adds OPPs from devicetree, and optionally initializes the current OPP state.

## Dependencies
The file depends on devicetree machine matching, clocks, runtime PM, OPP core APIs, Tegra fuse SKU information, and the public `<soc/tegra/common.h>` interface.

## Integration Points
Other Tegra drivers call `devm_tegra_core_dev_init_opp_table()` during probe to set up voltage/frequency tables. The helper coordinates OPP core state with generic power domains by ensuring runtime PM state allows the initial performance vote to be cached or applied.

## Risks
The helper returns `-ENODEV` for Tegra124+ or devices without supported hardware data, so callers must treat that as a nonfatal absence of OPP support where appropriate. Runtime PM is temporarily manipulated, which can interact with driver probe ordering. Missing clocks or zero clock rates fail initialization.

## Test and Build Signals
Build coverage requires Tegra common support and OPP APIs. Runtime signals include successful OPP table setup on Tegra20/30/114 devices with OPP devicetree data, graceful `-ENODEV` on unsupported cases, and correct initial voltage/performance vote when `params->init_state` is set.
