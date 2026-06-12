# Research: sources/linux/drivers/ntb/hw/epf/Makefile

## Purpose
This Makefile builds the generic endpoint-function NTB host driver.

## Important APIs/Data Structures
The single build rule is `obj-$(CONFIG_NTB_EPF) += ntb_hw_epf.o`.

## Control Flow
Kbuild compiles `ntb_hw_epf.o` whenever `CONFIG_NTB_EPF` is enabled.

## Dependencies
It depends on the local `NTB_EPF` Kconfig symbol and the parent hardware Makefile entering the `epf/` directory.

## Integration Points
It maps the EPF Kconfig option to the implementation in `ntb_hw_epf.c`.

## Risks
There are no helper objects listed, so implementation must remain self-contained in `ntb_hw_epf.c`.

## Test/Build Signals
With `CONFIG_NTB_EPF=m/y`, Kbuild should produce `ntb_hw_epf.o` and resolve symbols against PCI and NTB core APIs.
