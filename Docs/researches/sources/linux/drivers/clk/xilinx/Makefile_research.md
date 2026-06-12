# Research: sources/linux/drivers/clk/xilinx/Makefile

## Purpose
This Makefile links the Xilinx VCU and Clocking Wizard drivers according to their Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_XILINX_VCU) += xlnx_vcu.o`
- `obj-$(CONFIG_COMMON_CLK_XLNX_CLKWZRD) += clk-xlnx-clock-wizard.o`

## Control Flow
- Kbuild conditionally includes each driver based on the selected symbol and whether it is built-in or modular.

## Dependencies
- Depends on the corresponding Kconfig entries in this directory.

## Integration Points
- Keeps the VCU and Clocking Wizard drivers independent, matching their distinct compatible strings and runtime roles.

## Risks
- None in the Makefile itself beyond relying on the right Kconfig symbol selection.

## Test/Build Signals
- Build inclusion under each symbol is the only signal here.
