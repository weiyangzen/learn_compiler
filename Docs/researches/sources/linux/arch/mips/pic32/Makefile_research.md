# Research: sources/linux/arch/mips/pic32/Makefile

## Purpose
This Makefile is the top-level object wiring for the MIPS PIC32 port. It conditionally includes the common PIC32 support directory and the PIC32MZDA platform directory.

## Important APIs/data structures
- `obj-$(CONFIG_MACH_PIC32) += common/`
- `obj-$(CONFIG_PIC32MZDA) += pic32mzda/`

## Control flow
At build time, enabling `CONFIG_MACH_PIC32` pulls in shared PIC32 objects from `common/`. Enabling `CONFIG_PIC32MZDA` additionally descends into the SoC/platform-specific `pic32mzda/` directory.

## Dependencies
- Kconfig symbols `CONFIG_MACH_PIC32` and `CONFIG_PIC32MZDA`.
- Standard Kbuild recursion semantics.

## Integration points
- Connects the Kconfig selections in `arch/mips/pic32/Kconfig` to actual compilation units.
- Determines that platform-independent reset/IRQ code can be built even before a specific PIC32MZDA board is selected.

## Risks
- Minimal logic here means miswiring is unlikely, but if Kconfig symbols drift the PIC32 code could silently stop building.

## Test/build signals
- Presence of compiled objects from `common/` and `pic32mzda/` in the build output is the relevant signal.
- A missing subdirectory build usually points back to configuration rather than runtime issues.
