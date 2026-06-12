# Research: sources/linux/arch/x86/platform/intel/Makefile

## Purpose
This Makefile enables Intel IOSF mailbox interface support in the x86 platform tree.

## Important APIs/Data Structures
- `obj-$(CONFIG_IOSF_MBI) += iosf_mbi.o` ties the whole feature to one build symbol.

## Control Flow
- When `CONFIG_IOSF_MBI` is enabled, the IOSF mailbox driver is compiled and linked.

## Dependencies
- Depends on the IOSF MBI Kconfig symbol and PCI support.

## Integration Points
- Build-time connection between configuration and `iosf_mbi.c`.

## Risks
- None beyond standard configuration coupling; the file is a thin Kbuild selector.

## Test/Build Signals
- Build inclusion is the primary signal.
