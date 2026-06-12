# Research: sources/linux/drivers/net/slip/Makefile

## Purpose
This Makefile connects SLIP-related Kconfig symbols to compiled objects. It builds the main SLIP driver and the optional SLHC compression helper.

## Important APIs/Data Structures
- `obj-$(CONFIG_SLIP) += slip.o`
- `obj-$(CONFIG_SLHC) += slhc.o`

## Control Flow
There is no runtime flow. Kbuild expands each object assignment according to whether the corresponding symbol is built in, modular, or disabled.

## Dependencies
The Makefile depends on the sibling Kconfig for `CONFIG_SLIP` and `CONFIG_SLHC`. Source-level dependencies, such as TTY for SLIP and IP support for SLHC behavior, are handled outside this file.

## Integration Points
`slip.o` is the main serial-line network driver object. `slhc.o` provides exported compression symbols used when CSLIP compressed headers are enabled.

## Risks
If `SLIP_COMPRESSED` selects `SLHC`, `slhc.o` may be built even though it is not a visible user-facing option. Any new SLIP source file would need a corresponding object rule here.

## Test/Build Signals
Build verification is direct: enable `CONFIG_SLIP` and see `slip.o`; enable or select `CONFIG_SLHC` and see `slhc.o`. Module builds should produce modules with the same base names.
