# Research: sources/linux/drivers/ntb/hw/idt/Makefile

## Purpose
This Makefile builds the IDT NTB hardware driver when enabled.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_NTB_IDT) += ntb_hw_idt.o`.

## Control Flow
Kbuild compiles `ntb_hw_idt.o` according to the `CONFIG_NTB_IDT` tristate value.

## Dependencies
It depends on the local `NTB_IDT` Kconfig symbol and on the parent hardware Makefile entering the `idt/` directory.

## Integration Points
It maps the IDT Kconfig option to the IDT driver implementation file outside this work item.

## Risks
The Makefile assumes all required IDT driver code is linked through `ntb_hw_idt.o`. Any future split into helper objects would need this file updated.

## Test/Build Signals
With `CONFIG_NTB_IDT=m/y`, Kbuild should produce `ntb_hw_idt.o` and resolve its dependencies, including HWMON selected by Kconfig.
