# Research: sources/linux/drivers/net/ethernet/apple/Makefile

## Purpose
- This Makefile maps Apple Ethernet Kconfig symbols to their driver objects.
- It has one conditional object line for each supported Apple Ethernet driver in this directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_MACE) += mace.o` builds Power Mac MACE support.
- `obj-$(CONFIG_BMAC) += bmac.o` builds BMAC G3 Ethernet support.
- `obj-$(CONFIG_MACMACE) += macmace.o` builds Macintosh AV onboard MACE support.

## Control Flow
- Kbuild evaluates these lines after Kconfig selection and compiles only objects whose config symbol is built-in or modular.
- Each object is independent at this Makefile level; the individual C files provide their own runtime probe paths.

## Dependencies
- Depends on symbols defined in `apple/Kconfig` and the corresponding source files existing in the Apple Ethernet directory.
- Relies on standard kernel Kbuild behavior for built-in versus module selection.

## Integration Points
- Connects Apple Ethernet configuration choices to actual compiled driver objects.
- Sits below the broader Ethernet Makefile hierarchy and above the individual driver implementations.

## Risks
- A symbol/object mismatch would prevent the selected legacy driver from building.
- The Makefile does not express architecture dependencies itself, so correctness depends on Kconfig gating.

## Test/Build Signals
- Build signal is `mace.o`, `bmac.o`, or `macmace.o` appearing when their config symbols are enabled.
- There are no runtime tests in this file; validation is Kbuild object selection.
