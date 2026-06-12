# Research: sources/linux/drivers/clk/rockchip/clk.h

## Purpose
This header is the descriptor DSL and shared contract for the Rockchip clock/reset subsystem. It defines SoC register-offset macros, core provider and descriptor structs, branch-construction macros, and the public APIs used by SoC clock-controller files and reset-table files.

## Important APIs/data structures
- Register and address macros such as `RV1126B_*`, `RK3576_*`, and `RK3588_*`: encode CRU, gate, mux, reset, and special-register offsets per SoC family.
- `HIWORD_UPDATE(val, mask, shift)`: helper for Rockchip hiword-write register format.
- `struct rockchip_clk_provider`: runtime provider object holding `reg_base`, `clk_onecell_data`, GRF handles, and lock.
- `struct rockchip_pll_rate_table` and `struct rockchip_pll_clock`: shared format for PLL definitions across multiple PLL hardware types.
- `struct rockchip_cpuclk_rate_table` and `struct rockchip_cpuclk_reg_data`: CPU clock programming metadata.
- `enum rockchip_clk_branch_type` and `struct rockchip_clk_branch`: generic branch schema used by `clk.c`.
- Descriptor macros such as `PLL`, `COMPOSITE`, `COMPOSITE_FRAC`, `MUX`, `DIV`, `GATE`, `GATE_LINK`, `MMC`, `INVERTER`, and `FACTOR`: compactly populate `rockchip_clk_branch` or PLL structs.
- Public helper prototypes for provider setup, branch/PLL/armclk registration, restart registration, and soft-reset registration.

## Control flow
- This file does not execute logic itself beyond small inline lookup helpers.
- Compile-time macros expand SoC clock descriptions into arrays consumed later by `clk.c`.
- Inline helpers `rockchip_clk_get_lookup()` and `rockchip_clk_set_lookup()` provide direct access to the provider’s clock table.
- The `CONFIG_RESET_CONTROLLER` guard changes `rockchip_register_softrst_lut()` from a real external symbol to a no-op stub when reset-controller support is disabled.

## Dependencies
- Pulls in Linux IO, clock-provider, and hashtable headers.
- Assumes lower-level implementations exist for PLL, CPU clock, MMC, DDR, inverter, half-divider, and reset registration helpers.
- Includes dt-binding coupling indirectly through SoC files that use the IDs referenced in these macros and structs.

## Integration points
- SoC files like `clk-rv1126b.c` use the `PNAME`, `PLL`, and `COMPOSITE*` family heavily to describe hardware.
- `clk.c` consumes `rockchip_clk_branch`, `rockchip_pll_clock`, and provider APIs declared here.
- Reset-table files call the `*_rst_init` prototypes and `rockchip_register_softrst_lut()` contract declared here.

## Risks
- The header centralizes a large amount of register-layout knowledge; stale offsets can break multiple SoC drivers at once.
- Macro-heavy descriptors improve density but reduce type checking and debugger clarity.
- The branch DSL allows partially populated structs, so correctness depends on matching the chosen macro to the expected `branch_type`.
- Because many SoC-specific offsets coexist here, accidental reuse of the wrong macro family is an easy maintenance error.

## Test/build signals
- Primary signal is compile-time: SoC files should build cleanly using these macros and prototypes.
- Secondary signal is runtime registration success in provider-backed drivers that expand these descriptors.
- The reset-controller stub behavior under `!CONFIG_RESET_CONTROLLER` is also an intentional build-configuration signal.
