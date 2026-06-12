# Research: sources/linux/drivers/net/ethernet/natsemi/Makefile

## Purpose

This Makefile maps National Semiconductor Ethernet Kconfig symbols to their driver object files.

## Important APIs/data structures

- `obj-$(CONFIG_MACSONIC) += macsonic.o`
- `obj-$(CONFIG_MIPS_JAZZ_SONIC) += jazzsonic.o`
- `obj-$(CONFIG_NATSEMI) += natsemi.o`
- `obj-$(CONFIG_NS83820) += ns83820.o`
- `obj-$(CONFIG_XTENSA_XT2000_SONIC) += xtsonic.o`

## Control flow

- Kbuild evaluates each config symbol independently and compiles the selected object files.
- There is no subdirectory recursion in this Makefile.

## Dependencies

- Depends on symbols defined in `natsemi/Kconfig`.
- Depends on each listed C source existing in the same directory.
- SONIC variants share code through source-level inclusion or headers in their C files.

## Integration points

- Connects vendor Kconfig selections to concrete driver objects.
- Allows multiple NatSemi drivers to be built in the same kernel if their config symbols are enabled.

## Risks

- Symbol/object mismatch would skip a selected driver or build the wrong one.
- Shared SONIC code is not visible from this Makefile; build errors require checking individual C files.

## Test/build signals

- Enabling each config symbol should produce its matching `.o`.
- `CONFIG_MIPS_JAZZ_SONIC` specifically validates the `jazzsonic.o` rule for this work item.
