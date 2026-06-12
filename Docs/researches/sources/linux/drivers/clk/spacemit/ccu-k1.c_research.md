# Research: sources/linux/drivers/clk/spacemit/ccu-k1.c

## Purpose
This file describes the SpacemiT K1 clock tree as a large set of statically declared common-clock-framework providers. It models the K1 PLL, MPMU, APBC, and APMU domains, then binds those domains to device tree compatibles through a single platform driver.

## Important APIs/Data Structures
`CCU_PLL_DEFINE`, `CCU_FACTOR_GATE_DEFINE`, `CCU_MUX_GATE_DEFINE`, and related macros instantiate `struct ccu_pll` or `struct ccu_mix` objects for each hardware clock. `k1_ccu_*_hws[]` arrays map dt-binding clock IDs to `struct clk_hw *`, and `struct spacemit_ccu_data` packages each register block's clocks plus optional reset-controller name.

## Control Flow
Most of the file is declarative: rate tables, parent lists, and per-clock register encodings are built at compile time. Runtime flow is short: `k1_ccu_probe()` calls `spacemit_ccu_probe()`, which picks the matching `spacemit_ccu_data`, registers every clock in the selected `*_hws[]` array, and optionally exposes an auxiliary reset controller for the chosen compatible.

## Dependencies
The file depends on the shared SpacemiT helper layers in `ccu_common.h`, `ccu_pll.h`, `ccu_mix.h`, and `ccu_ddn.h`. It also relies on K1 syscon register definitions and dt-binding clock IDs from `soc/spacemit/k1-syscon.h` and `dt-bindings/clock/spacemit,k1-syscon.h`.

## Integration Points
The `of_k1_ccu_match[]` table splits one driver across `spacemit,k1-pll`, `spacemit,k1-syscon-mpmu`, `spacemit,k1-syscon-apbc`, `spacemit,k1-syscon-apmu`, and reset-only RCPU/APBC2 nodes. The clock names and indices are consumed by Linux device tree clients, while `reset_name` values such as `k1-apmu-reset` let the common probe publish auxiliary reset devices.

## Risks
The file encodes a very large amount of board-critical register knowledge in macros and tables, so index drift against the dt-binding header would silently miswire consumers. K1-specific quirks are embedded inline, including the write-only `APBC_TWSI8_CLK_RST` handling and the SSPA `bit3` requirement when `i2s_bclk` is selected, so refactors that normalize these clocks could break hardware behavior.

## Test/Build Signals
This unit is a loadable platform driver with `module_platform_driver(k1_ccu_driver)` and imports the `CLK_SPACEMIT` namespace. Useful build signals are successful compilation against the K1 dt-binding enums and successful runtime registration of each matched CCU block without `devm_clk_hw_register()` or reset auxiliary-device failures.
