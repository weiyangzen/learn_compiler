# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun55i-a523-r.c

## Purpose
This file implements the A523 reduced-domain R_CCU driver. It provides the always-on AHB/APB roots, timer, PWM, SPI, UART, I2C, PPU, IR, DMA, RTC, CPUCFG bus gates, and their reset lines for the A523 PRCM domain.

## Important APIs/Data Structures
- `r_ahb_apb_parents[]` is the core parent-data list, mixing oscillator inputs with main-CCU PLL providers.
- `SUNXI_CCU_M_DATA_WITH_MUX`, `SUNXI_CCU_MP_DATA_WITH_MUX_GATE`, `SUNXI_CCU_DUALDIV_MUX_GATE`, `SUNXI_CCU_MUX_DATA_WITH_GATE`, and `SUNXI_CCU_GATE_HW` model the reduced-domain root, mod, and gate clocks.
- `sun55i_a523_r_ccu_clks[]`, `sun55i_a523_r_hw_clks`, and `sun55i_a523_r_ccu_resets[]` encode the exported clocks and reset controller state.
- `sun55i_a523_r_ccu_desc` is the descriptor registered by the common sunxi CCU framework.

## Control Flow
- Static definitions first build the root clocks `r-ahb`, `r-apb0`, and `r-apb1`, then layer on timers, PWM, SPI, serial, and bus gates.
- `sun55i_a523_r_ccu_probe()` maps the R_CCU registers and hands the descriptor to `devm_sunxi_ccu_probe()` without additional register fixups.
- `module_platform_driver()` binds the implementation to `"allwinner,sun55i-a523-r-ccu"`.

## Dependencies
- Uses Linux clock/provider, module, and platform-device APIs.
- Depends on sunxi-ng common and reset helpers plus gate and divider/mux macros.
- Includes `ccu-sun55i-a523-r.h` for internal array sizing and clock numbering.
- Depends on external parent providers named `"hosc"`, `"losc"`, `"iosc"`, `"pll-periph"`, and `"pll-audio"`.

## Integration Points
- Acts as the PRCM-domain provider for always-on A523 peripherals.
- Supplies reset-controller services alongside clock registration.
- Connects R-domain peripherals to parent clocks exported by the main CCU.

## Risks
- Since there are no probe-time sanity fixups, correctness rests almost entirely on the static register descriptions and parent naming.
- Several gates are marked critical (`bus-r-dma`, `bus-r-cpucfg`), so accidental disablement elsewhere in the clock framework would be high impact.
- Cross-provider dependencies on main-CCU parent names make this driver sensitive to naming consistency across files.

## Test/Build Signals
- Build integration depends on the A523 R_CCU dt-binding headers and sunxi CCU helper APIs.
- Runtime success is signaled by successful platform binding and `devm_sunxi_ccu_probe()` completion.
- Important functional signals include working serial/I2C/IR access from the reduced domain and correct reset behavior for R-domain peripherals.
