# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun55i-a523-mcu.c

## Purpose
This file implements the dedicated MCU-side CCU for the Allwinner A523. It describes the auxiliary audio PLL, DSP/audio clocks, MCU timers, DMA/pubsram/RISC-V support clocks, and the associated reset lines for the MCU subsystem.

## Important APIs/Data Structures
- `pll_audio1_sdm_table[]` defines sigma-delta operating points for the MCU-local audio PLL.
- `struct ccu_nm pll_audio1_clk` models the PLL, while fixed-factor children `pll_audio1_div2_clk` and `pll_audio1_div5_clk` expose the practical audio outputs used by the rest of the file.
- Parent-data arrays such as `osc24M`, `ahb`, `apb`, `dsp_parents`, `i2s_parents`, and `timer_parents` express cross-controller dependencies on main-CCU and R-CCU clocks.
- `sun55i_a523_mcu_ccu_clks[]`, `sun55i_a523_mcu_hw_clks`, and `sun55i_a523_mcu_ccu_resets[]` provide the registration/export description.
- `sun55i_a523_mcu_ccu_desc` packages everything for `devm_sunxi_ccu_probe()`.

## Control Flow
- The file statically builds the MCU clock tree around PLL_AUDIO1, DSP, audio interfaces, MCU timers, and bus gates.
- `sun55i_a523_mcu_ccu_probe()` maps MMIO, reads the PLL_AUDIO1 register, sets the generic PLL enable/LDO/lock bits that the clock framework does not model directly, forces the BSP-default programmable dividers `p1 = 5` and `p0 = 2`, then writes the sanitized value back.
- Probe registers the clock/reset provider via `devm_sunxi_ccu_probe()`.
- A standard platform driver binds the implementation to `"allwinner,sun55i-a523-mcu-ccu"`.

## Dependencies
- Uses Linux clock/provider, IO, module, and platform-device APIs.
- Depends on sunxi-ng helpers from `ccu_common.h`, `ccu_reset.h`, `ccu_div.h`, `ccu_gate.h`, `ccu_mp.h`, `ccu_mult.h`, and `ccu_nm.h`.
- Includes A523 MCU dt-bindings directly in the `.c` file instead of relying on a sibling local header.
- Relies on external providers named `"pll-audio0-4x"`, `"pll-periph0-300m"`, `"mbus"`, `"r-ahb"`, and `"r-apb0"`, so it is not standalone.

## Integration Points
- Integrates MCU-local peripherals with clocks from the main A523 CCU and the A523 R_CCU through `fw_name` parent references.
- Exports clocks for DSP/audio/RISC-V/MCU blocks to downstream DT consumers.
- Provides a reset controller for MCU subsystem peripherals through the same descriptor.

## Risks
- The code explicitly notes uncertainty about DSP parent ordering and some parent guesses from BSP/manual inconsistencies, so certain paths may still be provisional.
- Probe hardcodes PLL divider defaults because the generic framework does not model all register semantics; unexpected firmware or silicon settings could conflict with those assumptions.
- Cross-controller parent names must match providers from other CCU drivers exactly; naming drift would break clock topology at runtime.

## Test/Build Signals
- Build-time integration depends on the A523 MCU dt-binding headers and shared sunxi CCU helper symbols resolving correctly.
- Runtime success is primarily `devm_sunxi_ccu_probe()` returning 0 after the PLL sanitization step.
- Functional testing should cover MCU audio-rate generation, DSP parent selection, and any RISC-V/MCU timer consumers because several clocks depend on cross-provider parent names.
