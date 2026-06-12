# Research: sources/linux/drivers/clk/stm32/clk-stm32mp13.c

## Purpose
This file provides the STM32MP13 RCC clock driver on top of the shared `clk-stm32-core` framework. It encodes the MP13 gate, divider, mux, and composite topology; describes which clocks are security-gated by RCC secure-status bits; and wires the SoC data into a platform driver for `st,stm32mp13-rcc`.

## Important APIs/data structures
- Static register metadata arrays `stm32mp13_gates[]`, `stm32mp13_dividers[]`, and `stm32mp13_muxes[]`.
- `struct clk_stm32_securiy` and `stm32mp13_security[]`: map `sec_id` values to RCC secure-status registers and bits.
- Large sets of static `struct clk_stm32_gate`, `clk_stm32_div`, `clk_stm32_mux`, and `clk_stm32_composite` objects, each initialized with `CLK_HW_INIT*` macros and generic ops from `clk-stm32-core`.
- `stm32mp13_clock_cfg[]`: ordered list of all clocks to register, built with `STM32_*_CFG` macros.
- `struct multi_mux` and `stm32_mp13_multi_mux[]`: pair logical clocks that share one hardware mux selector.
- `stm32mp13_clock_data`, `stm32mp13_reset_data`, and `stm32mp13_data`: the bundles passed to the generic RCC core.

## Control flow
Platform probe maps the RCC resource with `devm_platform_ioremap_resource` and hands control to `stm32_rcc_init(dev, stm32mp13_match_data, base)`. The generic core then registers resets and walks `stm32mp13_clock_cfg[]`.

During registration, `stm32mp13_clock_is_provided_by_secure()` is consulted for any `clock_config` whose `sec_id` is not `SECF_NONE`. It indexes `stm32mp13_security[]`, reads the relevant secure-status register, and returns nonzero when the clock is owned by secure world, causing the generic iterator to skip that clock.

At runtime, most behavior comes from generic ops. The MP13-specific addition is shared-mux coordination: `stm32mp13_is_multi_mux()` checks whether a composite clock’s `mux_id` is one of the shared selectors in `stm32_mp13_multi_mux[]` and returns the sibling `clk_hw`. Generic composite parent changes then reparent that sibling and safe-mux logic can avoid leaving a shared selector in a hazardous state.

## Dependencies
- Shared STM32 clock core from `clk-stm32-core.h` / `clk-stm32-core.c`.
- Shared reset registration from `reset-stm32.h`.
- MP13-specific register definitions from `stm32mp13_rcc.h`.
- Clock binding constants from `<dt-bindings/clock/stm32mp13-clks.h>`.
- Linux platform driver and MMIO infrastructure.

## Integration points
- Uses `stm32_rcc_init` for provider publication and `stm32_rcc_reset_init` indirectly for reset exposure.
- Exports clock ids defined in the MP13 dt-binding header for peripheral consumers.
- Integrates with secure firmware partitioning by suppressing clocks whose secure RCC bits are set.
- Shared mux relationships explicitly couple pairs such as SPI2/SPI3, I2C1/I2C2, and MCO outputs to the generic composite reparent flow.

## Risks
- Security filtering is read-only and binary: a transient or bootloader-programmed secure bit makes the clock disappear from the non-secure provider entirely.
- Shared-mux correctness depends on the hand-maintained `stm32_mp13_multi_mux[]` table matching the mux ids used in the clock objects.
- The file contains many static clock object declarations; id mismatches between `clock_cfg[]`, gate/mux/divider arrays, and DT bindings are easy to introduce and hard to spot without runtime coverage.

## Test/build signals
- Strong compile-time signals: the static arrays and object initializers are tightly typed against `clk-stm32-core.h`, `stm32mp13_rcc.h`, and the dt-binding ids.
- Probe success on MP13 requires MMIO mapping, reset provider registration, security filtering, and provider registration all to work.
- Runtime coverage comes from peripheral drivers requesting gated or composite kernel clocks and from suspend/unused-clock cleanup paths exercising gate counters and safe mux logic.
