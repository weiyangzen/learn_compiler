# Research: sources/linux/drivers/clk/xilinx/Kconfig

## Purpose
This Kconfig file controls two Xilinx clock-related drivers: the VCU logicore clock/init driver and the Clocking Wizard programmable clock generator.

## Important APIs/Data Structures
- `config XILINX_VCU` enables the VCU logicore clock/isolation driver and selects `REGMAP_MMIO`.
- `config COMMON_CLK_XLNX_CLKWZRD` enables the Clocking Wizard driver.

## Control Flow
- Symbols allow `tristate` build mode, so both drivers can be built-in or modular.
- Selected symbols determine which objects are linked from the local Makefile.

## Dependencies
- `XILINX_VCU` depends on `HAS_IOMEM`.
- `COMMON_CLK_XLNX_CLKWZRD` depends on OF and MMIO access.

## Integration Points
- These symbols gate `xlnx_vcu.o` and `clk-xlnx-clock-wizard.o`.

## Risks
- The VCU help text mixes isolation and clock configuration responsibilities; deployments must understand it is more than a pure clock provider.

## Test/Build Signals
- Build success across built-in and module configurations is the main signal.
- No tests are defined here.
