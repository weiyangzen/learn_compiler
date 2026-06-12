# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/Makefile

## Purpose
- Defines which CS5536 southbridge virtual-support-module objects are built for Loongson systems.

## Important APIs/Data Structures
- When `CONFIG_CS5536` is enabled, the Makefile links `cs5536_pci.o`, IDE, ACC, OHCI, ISA, and EHCI support.
- `CONFIG_CS5536_MFGPT` additionally links `cs5536_mfgpt.o`.

## Control Flow
- Kbuild includes the southbridge PCI-configuration virtualization helpers unconditionally for CS5536-enabled builds and adds the timer support only when the MFGPT option is selected.

## Dependencies
- Depends on the parent Loongson Kconfig CS5536 symbols.

## Integration Points
- This file is the build-time root of the CS5536 virtual support module layer used by Loongson 2F boards.

## Risks
- Dropping one of these objects from the list can leave a functional CS5536 block invisible or partially emulated at PCI-config time.

## Test/Build Signals
- The generated object list is the build signal.
- Runtime confirmation comes from successful CS5536 PCI enumeration and optional timer availability.
