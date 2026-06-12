# Research: sources/linux/drivers/clk/meson/g12a-aoclk.c

## Purpose
Describes the always-on clock controller for the Meson G12A family. The file mixes always-on peripheral gates, low-frequency RTC/CEC clock synthesis, AO SARADC clocking, and AO reset-line metadata, then registers the bundle through the AO-specific Meson clock-controller probe.

## Important APIs/Data Structures
- `G12A_AO_PCLK` macro expansion over `MESON_PCLK`: defines many AO-domain gate clocks driven from `mpeg-clk`.
- `g12a_32k_div_table` plus `struct meson_clk_dualdiv_data`: precise 32 KHz synthesis reused by both `ao_32k_by_oscin` and `ao_cec`.
- `g12a_ao_cts_rtc_oscin` and `g12a_ao_clk81`: AO muxes that bridge internally synthesized 32 KHz, external 32 KHz, and the legacy `mpeg-clk` path.
- `g12a_ao_reset[]`: AO reset index-to-bit mapping used by the reset controller facet of the AO clock block.
- `struct meson_aoclk_data g12a_ao_clkc_data`: packages reset metadata and `clk_hw` registrations for AO probe.

## Control Flow
1. The file declares AO gate clocks for UART, I2C, IR, mailbox, SRAM, and related always-on blocks.
2. It builds two nearly identical low-frequency pipelines:
   - `cts_oscin` -> pre-gate -> dual-divider -> mux -> final gate for `ao_32k_by_oscin`.
   - `cts_oscin` -> pre-gate -> dual-divider -> mux -> final gate for `ao_cec`.
3. It exposes `ao_cts_rtc_oscin` as a mux between the synthesized 32 KHz clock and an external 32 KHz input.
4. `g12a_ao_clk81` offers a read-only mux between `mpeg-clk` and the RTC/oscin path; comments note a legacy PWM binding relies on its global name.
5. SARADC is then modeled as mux -> divider -> gate.
6. Probe uses `meson_aoclkc_probe`, which consumes the bundled reset and clock metadata.

## Dependencies
- Meson AO framework from `meson-aoclk.h`.
- Shared helpers from `clk-regmap.h` and `clk-dualdiv.h`.
- Device-tree bindings for AO clocks and resets from `dt-bindings/clock/g12a-aoclkc.h` and `dt-bindings/reset/g12a-aoclkc.h`.
- External parents such as `mpeg-clk`, `xtal`, and `ext-32k-0`.

## Integration Points
- Device tree compatible: `amlogic,meson-g12a-aoclkc`.
- Serves AO-domain peripheral drivers and any consumer needing the AO 32 KHz or AO CEC clock paths.
- Also acts as a reset provider for a small set of AO peripherals through `g12a_ao_reset`.
- Reuses the generic dual-divider helper from `clk-dualdiv.c` for accurate suspend/CEC-friendly rates.

## Risks
- Many AO gates are still marked `CLK_IGNORE_UNUSED`, and the comment explicitly invites cleanup; removing the flag without auditing consumers can break always-on peripherals.
- `g12a_ao_clk81` is read-only partly to preserve legacy behavior, indicating historical binding debt around global clock names.
- Low-frequency RTC/CEC paths are table-driven and accuracy-sensitive, so seemingly small table or parent changes can impact suspend or CEC behavior.

## Test/Build Signals
- Build signals include successful compilation against AO-specific Meson helpers and reset/clock dt-bindings.
- Probe success depends on `meson_aoclkc_probe` accepting both the clock graph and reset metadata.
- Runtime validation comes from AO UART/I2C/IR/SARADC availability, working CEC timing, and correct 32 KHz sourcing during low-power scenarios.
