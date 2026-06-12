# Research: sources/linux/drivers/misc/rp1/Makefile

## Purpose
Connects the `MISC_RP1` Kconfig symbol to the RP1 PCI driver object.

## Important APIs/Data Structures
Uses `obj-$(CONFIG_MISC_RP1) += rp1_pci.o`.

## Control Flow
Kbuild includes `rp1_pci.o` in the build when the RP1 driver is enabled.

## Dependencies
Depends on Kbuild and the `CONFIG_MISC_RP1` symbol.

## Integration Points
Pairs with `rp1/Kconfig` and the implementation in `rp1_pci.c`.

## Risks
No runtime risk; build issues would come from symbol naming mismatch or missing implementation object.

## Test/Build Signals
Compile with `CONFIG_MISC_RP1=y` and `m` to verify built-in and module paths.
