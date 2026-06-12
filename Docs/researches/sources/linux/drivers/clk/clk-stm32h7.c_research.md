# Research: sources/linux/drivers/clk/clk-stm32h7.c

## Purpose
This file implements the STM32H7 RCC clock-controller driver. It constructs the full clock tree for the SoC, including root muxes, oscillators, PLL VCOs with fractional support, output divider fragments, bus clocks, kernel/peripheral composites, RTC selection, and MCO outputs, then exports them through a onecell OF provider.

## Important APIs and data structures
- Global `base` and `hws` hold the mapped RCC register base and exported `clk_hw` array.
- `struct stm32_ready_gate` extends `clk_gate` with a ready bit for oscillators and PLLs that require post-enable/post-disable polling.
- `struct composite_clk_cfg` and `struct composite_clk_gcfg` describe composite mux/divider/gate clocks used for ODFs, kernel clocks, RTC, and MCOs.
- `struct stm32_pll_obj` and embedded `struct stm32_fractional_divider` model the H7 PLL VCO block, including M/N fields and optional fractional addend.
- `clk_register_stm32_pll()`, `clk_register_ready_gate()`, `clk_register_stm32_timer_ker()`, and `get_cfg_composite_div()` are the main registration helpers.

## Control flow
- Initialization happens in `stm32h7_rcc_init()` through `CLK_OF_DECLARE_DRIVER`, so this is early clock-controller setup.
- The function allocates a onecell `clk_hw` table, maps RCC registers, optionally resolves syscfg and permanently disables backup-domain protection, then captures HSE/LSE/I2S parent names from DT.
- It registers internal fixed-rate sources, an external DSI PHY placeholder, the HSI divider, an HSE-to-1MHz divider, and several root muxes (`per_ck`, `pllsrc`, `sys_ck`, `tracein_ck`).
- `register_core_and_bus_clocks()` creates the domain and APB hierarchy including the timer kernel clocks that derive extra multipliers from TIMPRE and APB prescaler state.
- Oscillators such as HSI, CSI, RC48, LSI, HSE, and LSE are registered as ready gates that poll hardware ready bits on enable/disable.
- Each PLL VCO is registered with `clk_register_stm32_pll()`, then each of its three output divider fragments (`pll*_p/q/r`) is created as a composite clock whose divider and gate temporarily disable the PLL before mutating live divider registers.
- Large tables `pclk[]` and `kclk[]` drive registration of peripheral bus gates and kernel composite clocks, while dedicated composite descriptions create RTC and MCO clocks.
- Finally the file publishes the onecell OF provider.

## Dependencies
- Linux common clock framework, OF onecell provider API, and early `CLK_OF_DECLARE_DRIVER`.
- MMIO register access and syscon/regmap for backup-domain control.
- DT binding indices from `dt-bindings/clock/stm32h7-clks.h`.

## Integration points
- Compatible string is `st,stm32h743-rcc`.
- DT parent ordering matters: HSE, LSE, and optional I2S clocks are pulled by index and then injected into several parent arrays.
- Consumers use the onecell provider indices defined in the STM32H7 DT binding header.
- The driver uses a `st,syscfg` phandle when available to clear backup-domain protection before RTC/LSE use.

## Risks
- The driver is heavily table-driven; a wrong index or parent array entry can miswire large parts of the SoC clock tree.
- ODF divider/gate changes explicitly disable and re-enable PLLs around register writes, which is safe for hardware programming but potentially disruptive to shared consumers.
- Several clocks rely on inferred live register semantics, such as timer kernel multipliers and fractional PLL state, so undocumented silicon differences could break recalc accuracy.
- Internal fixed-rate registrations include placeholder or nominal values such as `ck_dsi_phy` and `clk-rc48`, which may not reflect board-specific reality if external configuration differs.

## Test/build signals
- Early registration via `CLK_OF_DECLARE_DRIVER()` is the key build-time integration path.
- Runtime validation is whether the OF provider exports the expected number of clocks and whether oscillator/PLL ready-bit polling succeeds during use.
- No selftests or debugfs interfaces are present; successful boot-time clock consumption is the main signal.
