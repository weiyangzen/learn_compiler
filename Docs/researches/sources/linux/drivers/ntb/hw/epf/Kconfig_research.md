# Research: sources/linux/drivers/ntb/hw/epf/Kconfig

## Purpose
This file defines the generic PCI endpoint-function NTB host driver configuration option.

## Important APIs/Data Structures
The key symbol is `NTB_EPF`, a tristate named "Generic EPF Non-Transparent Bridge support".

## Control Flow
When selected, `CONFIG_NTB_EPF` enables the EPF host-side NTB driver object through the local Makefile.

## Dependencies
This file does not declare explicit dependencies beyond the parent NTB hardware menu context.

## Integration Points
`CONFIG_NTB_EPF` drives `drivers/ntb/hw/epf/Makefile` and enables the PCI driver implemented in `ntb_hw_epf.c`.

## Risks
No explicit PCI dependency is listed locally, so it relies on the parent `NTB` dependency and build context. The help text is brief and does not name supported endpoint platforms.

## Test/Build Signals
Kconfig and build tests should verify the symbol is visible under NTB hardware options and that `CONFIG_NTB_EPF=m/y` builds `ntb_hw_epf.o`.
