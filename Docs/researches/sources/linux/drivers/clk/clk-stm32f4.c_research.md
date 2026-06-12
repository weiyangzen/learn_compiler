# Research: sources/linux/drivers/clk/clk-stm32f4.c

## Purpose
This file is the RCC clock-controller driver for several STM32F4/F7 families. It builds the SoC clock tree from RCC registers, registers PLL/VCO blocks, APB multiplier clocks, RTC/LSE/LSI special clocks, a large set of gate clocks, and family-specific auxiliary mux/gate composites, then exports them through the OF clock provider API.

## Important APIs and data structures
- `struct stm32f4_gate_data` describes leaf bus/peripheral gates for each SoC variant.
- `struct stm32f4_pll`, `struct stm32f4_pll_div`, and `struct stm32f4_pll_ssc` implement VCO enable/rate control, output dividers, and optional spread-spectrum configuration.
- `struct stm32_aux_clk` describes family-specific composite clocks with optional mux and gate pieces.
- `struct stm32f4_clk_data` packages all per-compatible data tables: gate list, gate bitmap, PLL layout, aux-clock list, and primary-clock count.
- Helper registrations include `clk_register_apb_mul()`, `stm32f4_rcc_register_pll()`, `clk_register_rgate()` for backup-domain-aware gates, `stm32_register_cclk()` for RTC composite control, and `stm32_register_aux_clk()` for family-specific composites.
- `stm32f4_rcc_lookup_clk_idx()` converts DT primary/secondary indices into offsets in the exported `clks[]` array using gate bitmaps.

## Control flow
- Initialization begins in `stm32f4_rcc_init()` via `CLK_OF_DECLARE_DRIVER`, so this runs during early OF clock-controller setup rather than normal platform-driver probing.
- It maps the RCC registers, optionally resolves the syscfg regmap for backup-domain write-protection control, selects the correct per-family data table from `stm32f4_of_match`, allocates the exported `clks[]` array, and captures HSE and optional I2S external parent names from DT.
- The driver registers the primary root clocks and PLL source mux, derives `vco_in` from `pllm`, registers the main PLL plus PLLI2S/PLLSAI VCOs and their output dividers, then builds the system mux and AHB/APB divider hierarchy.
- It registers APB timer multiplier clocks, fixed-factor `systick` and `fclk`, then iterates the variant-specific gate table to install hundreds of peripheral gates at the correct exported indices.
- Special low-speed clocks (`lsi`, `lse`) use `clk_register_rgate()`, which temporarily disables backup-domain write protection and polls ready bits. RTC uses `stm32_register_cclk()` so mux changes also reset the backup domain safely.
- Family-specific auxiliary clocks are created from `stm32_aux_clk` tables, covering things like SAI, I2S, LCD-TFT, DSI, SPDIF, UART/I2C kernel clocks, SD muxes, and DFSDM.
- Finally the driver publishes the OF provider, and if spread-spectrum properties are present it parses them and applies SSC configuration to the main PLL with `stm32f4_pll_init_ssc()`.

## Dependencies
- Linux common clock framework, OF clock provider API, and early `CLK_OF_DECLARE_DRIVER` registration.
- MMIO register access plus syscon/regmap access for backup-domain write-protection control.
- DT bindings from `dt-bindings/clock/stm32fx-clock.h`.
- Optional DT spread-spectrum properties `st,ssc-modfreq-hz`, `st,ssc-moddepth-permyriad`, and `st,ssc-modmethod`.

## Integration points
- Compatible strings cover `st,stm32f42xx-rcc`, `st,stm32f469-rcc`, `st,stm32f746-rcc`, and `st,stm32f769-rcc`.
- Parent clock names come from DT order: HSE first, optional I2S external source second.
- OF clients consume clocks using the STM32 two-cell binding, and `stm32f4_rcc_lookup_clk()` maps those indices into the internal array.
- The driver optionally uses a `st,syscfg` phandle to control backup-domain write protection.

## Risks
- This is a large variant-multiplexed driver; wrong per-family tables or gate bitmaps misindex clocks for consumers even if compilation succeeds.
- PLL and divider programming often disable a live PLL before changing rates, which can disturb dependent clocks if parent ownership is misunderstood.
- Backup-domain writes are delicate: RTC/LSE muxing and gating intentionally disable write protection and may soft-reset the backup domain, which is invasive.
- The spread-spectrum path depends on correct DT values and modifies the main PLL’s behavior after registration.

## Test/build signals
- The file is wired for early clock-controller bring-up through `CLK_OF_DECLARE_DRIVER()` macros, which is the main build/integration signal.
- Successful registration means the OF provider appears and family-specific clocks resolve at the expected DT indices.
- There are no unit tests here; runtime validation relies on boot-time clock-tree bring-up, ready-bit polling, and absence of registration errors or warning logs.
