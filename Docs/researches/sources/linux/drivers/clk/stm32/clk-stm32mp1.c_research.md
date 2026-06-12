# Research: sources/linux/drivers/clk/stm32/clk-stm32mp1.c

## Purpose
This file is the older, STM32MP1-specific RCC clock driver that predates the shared `clk-stm32-core` framework. It defines the MP1 clock tree, custom clock types for shared gates/muxes, PLLs, timer kernel clocks, and RTC divider behavior, then registers the RCC clock and reset providers for `st,stm32mp1-rcc` and `st,stm32mp1-rcc-secure`.

## Important APIs/data structures
- Local `struct clock_config`: MP1-specific registration record with names, parent arrays, flags, opaque config payload, and a registration callback.
- Shared-resource helpers `struct stm32_mmux` / `stm32_clk_mmux` and `struct stm32_mgate` / `stm32_clk_mgate`: model muxes and gates physically shared by multiple logical clocks.
- `struct stm32_pll_obj`: custom PLL `clk_hw` with embedded read-only parent mux and rate calculation from `DIVM`, `DIVN`, and fractional registers.
- `struct timer_cker`: custom timer-kernel clock implementing the APB prescaler / `TIMPRE` multiplication policy.
- `mp1_gate_clk_ops`, `mp1_mgate_clk_ops`, `clk_mmux_ops`, `pll_ops`, `timer_ker_ops`, `rtc_div_clk_ops`: custom ops used where generic CCF helpers are insufficient.
- `stm32mp1_clock_cfg[]`: the master static clock description table covering fixed factors, gates, muxes, composites, PLLs, timer kernels, and special dividers.
- `stm32mp1_reset_data`, `stm32mp1_data`, `stm32mp1_data_secure`, `stm32mp1_match_data[]`: OF match-time data selecting normal or secure registration policy.

## Control flow
Probe begins in `stm32mp1_rcc_clocks_probe`, which first calls `get_clock_deps()` to acquire external oscillator inputs by name from DT, then maps the RCC block in `stm32mp1_rcc_init`. `stm32_rcc_init` resolves the OF match, registers the reset controller with `stm32_rcc_reset_init`, and then calls the local `stm32_rcc_clock_init`.

Clock initialization allocates a `clk_hw_onecell_data` sized by `maxbinding`, fills all slots with `ERR_PTR(-ENOENT)`, iterates `stm32mp1_clock_cfg[]`, applies `check_security` only for the secure compatible, and registers each clock through `stm32_register_hw_clk`. That helper dispatches into a type-specific callback such as `_clk_hw_register_gate`, `_clk_stm32_register_gate`, `_clk_stm32_register_composite`, `_clk_register_pll`, or `_clk_register_cktim`, then stores the resulting `clk_hw` at the binding id. Finally `of_clk_add_hw_provider` exposes the whole provider.

Several custom clock behaviors matter. `mp1_gate_clk_disable` clears hardware bits through paired clear registers instead of read-modify-write. Multi-gates track a software mask so the shared hardware gate is only disabled when the last logical consumer drops out. Multi-mux parent changes call `clk_hw_reparent` on sibling clocks that share the same selector. PLL rate calculation reads hardware coefficients directly; enabling waits for the ready bit with a bounded udelay loop because ordinary polling helpers are unsafe in this context. Timer kernel clocks derive either 1x, 2x, or 4x parent rate based on APB prescalers and the `TIMPRE` bit. RTC divider logic only applies when the currently selected parent is `ck_hse`.

## Dependencies
- Linux CCF core and helpers (`clk_hw_register_*`, `clk_mux_ops`, `clk_divider_ops`, `clk_gate_ops`).
- Device tree clock bindings from `<dt-bindings/clock/stm32mp1-clks.h>`.
- MMIO helpers, spinlocks, platform driver core, and reset controller registration via `reset-stm32.h`.
- External oscillator/provider names in DT: `"hsi"`, `"hse"`, `"csi"`, `"lsi"`, and `"lse"`.

## Integration points
- Exposes the clock provider consumed by STM32MP1 peripheral drivers through the DT binding ids.
- Registers the RCC reset controller through the shared reset implementation.
- The secure-compatible path uses `stm32_check_security` and the `stm32mp1_clock_secured[]` list to avoid registering clocks reserved to secure world.
- `stm32mp1_rcc_clocks_remove` removes child clock providers on driver removal.

## Risks
- This file duplicates concepts that newer SoCs moved into `clk-stm32-core`, so maintenance drift is possible if bugs are fixed only in the generic path.
- Shared-gate and shared-mux state is tracked in driver-local software structures; out-of-band firmware changes can make sibling state inaccurate.
- PLL enable waits only a fixed number of 120 microsecond delays; marginal hardware or clock-source instability could surface as spurious enable failures.
- `stm32mp1_reset_data.nr_lines = STM32MP1_RESET_ID_MASK` looks mask-shaped rather than count-shaped, so the reset namespace semantics depend on how ids are encoded by consumers.

## Test/build signals
- Build coverage is broad because this file defines its own data structures, macros, and platform driver; most API breakage is compile-time visible.
- Runtime signals include successful oscillator dependency lookup, RCC MMIO mapping, reset registration, and provider publication during MP1 boot.
- Peripheral subsystems exercising PLL outputs, timer kernel clocks, shared muxes, and RTC clocking provide implicit functional coverage, but there are no dedicated self-tests.
