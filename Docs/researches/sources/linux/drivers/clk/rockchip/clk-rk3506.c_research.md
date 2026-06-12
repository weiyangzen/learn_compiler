# Research: sources/linux/drivers/clk/rockchip/clk-rk3506.c

## Purpose
This file describes the RK3506 CRU clock tree, including its PLLs, multi-parent core clocking, PMU-side 32 kHz and reference generation, audio-oriented fractional matrix clocks, reset initialization, and reboot integration. Compared with older Rockchip clock drivers, it reflects a newer SoC with heavier use of matrix-style fractional clocks and a dedicated PVTPLL source handoff.

## Important APIs/data structures
- `struct rockchip_pll_rate_table rk3506_pll_rates[]` provides integer and fractional operating points for `gpll`, `v0pll`, and `v1pll`.
- `struct rockchip_cpuclk_rate_table rk3506_cpuclk_rates[]` describes safe `aclk_core` and `pclk_core` divider programming for each supported CPU rate.
- `PNAME(...)` arrays are especially important here because many branches choose among PLL gates, divided PLL outputs, internal voice/common matrix clocks, external SAI inputs, PMU references, and 32 kHz sources.
- `struct rockchip_pll_clock rk3506_pll_clks[]` declares the three main PLLs, all using the RK3328-style PLL helper.
- `struct rockchip_clk_branch rk3506_armclk` is a standalone `MUX` definition for the CPU core clock; it is registered through `rockchip_clk_register_armclk_multi_pll()`, not the older `rockchip_clk_register_armclk()` path.
- `struct rockchip_clk_branch rk3506_clk_branches[]` contains the main branch inventory. Notable categories include fractional UART/voice/common matrices, CAN/PWM/PDM/audio routing, SDMMC, VOP clocks, PMU reference clocks, 32 kHz generation, secure namespace clocks, and IO clocks.
- `PVTPLL_SRC_SEL_PVTPLL` is a SoC-specific post-init register value written after provider setup.

## Control flow
`rk3506_clk_init()` is reachable through both `CLK_OF_DECLARE` and a built-in platform driver probe dispatcher.

The init sequence is:
1. Compute the maximum clock ID from `rk3506_clk_branches[]`.
2. Map the CRU register block with `of_iomap()`.
3. Allocate the clock provider via `rockchip_clk_init()`.
4. Register PLLs.
5. Register the CPU core clock with `rockchip_clk_register_armclk_multi_pll()` using `rk3506_armclk` and the SoC-specific CPU divider table.
6. Register all branch clocks.
7. Call `rk3506_rst_init(np, reg_base)` for reset setup.
8. Register the restart notifier and publish the provider.
9. Write `PVTPLL_SRC_SEL_PVTPLL` to `RK3506_CLKSEL_CON(15)` so the core path selects the PVTPLL source after initialization.

The built-in platform driver uses `clk_rk3506_match_table[]` and `clk_rk3506_probe()` to dispatch to `rk3506_clk_init()` based on compatible data.

## Dependencies
- Linux clock provider, OF, platform, and `syscore_ops` headers.
- Local Rockchip framework helpers from `clk.h`.
- RK3506 clock IDs from `dt-bindings/clock/rockchip,rk3506-cru.h`.
- A local `rk3506_rst_init()` helper, defined outside the snippets above but clearly required by the registration flow.

## Integration points
- Exposes the `rockchip,rk3506-cru` OF clock provider for all RK3506 consumers.
- Connects CRU global reset to the reboot path with `rockchip_register_restart_notifier()`.
- Integrates reset handling through `rk3506_rst_init()`.
- Supplies clocks for audio-heavy peripherals and timing sources: SAI, ASRC, PDM, SPDIF-related paths, timers, CAN, PWM, SDMMC, VOP, GPIO debounce, PMU 32 kHz consumers, WiFi reference output, and secure crypto namespace clocks.
- The explicit PVTPLL source write indicates coupling with hardware power/voltage tracking behavior outside the generic branch registration logic.

## Risks
- The clock tree is dense with fractional matrix clocks and many alternative parents; this gives flexibility but increases the chance of subtle parent-selection bugs.
- `armclk` registration uses the multi-PLL helper rather than the classic CPU clock helper, so maintenance needs to respect that different abstraction.
- The post-registration `writel_relaxed()` changes CPU source selection after the provider is already published. If surrounding assumptions change, this could create ordering-sensitive bugs.
- There is no explicit `rockchip_clk_protect_critical()` list in this file; correctness instead depends on branch flags such as `CLK_IS_CRITICAL` on individual definitions.
- The mixed early-init plus platform-driver structure carries the same duplication/ordering caution seen in other newer Rockchip clock files.

## Test/build signals
- Build signal: this file should compile only when the RK3506 clock IDs and local Rockchip clock macros remain aligned with the large branch table.
- Boot/runtime signal: successful init requires CRU mapping, provider creation, reset setup, and the final PVTPLL source write to complete without fault.
- Functional signals include CPU frequency switching, timer sourcing, audio routing through the fractional matrix clocks, PMU 32 kHz consumers, SDMMC timing, and display clock generation.
- Likely failure indicators are early boot log messages from mapping/provider init and subsystem-specific clocking faults in audio, timers, or storage when branch definitions are wrong.
