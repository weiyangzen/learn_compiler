# Research: sources/linux/drivers/net/ethernet/alacritech/Makefile

## Purpose
This Makefile wires the Alacritech SLICOSS driver object into the kernel build.

## Important APIs and Data Structures
The single build rule is `obj-$(CONFIG_SLICOSS) += slicoss.o`. There are no composite objects or generated files.

## Control Flow
Kbuild includes `slicoss.o` only when `CONFIG_SLICOSS` is enabled as built-in or module. If the option is disabled, no Alacritech object from this directory is built.

## Dependencies
The rule depends on `CONFIG_SLICOSS`, which is declared in the sibling Kconfig and itself depends on PCI and selects CRC32.

## Integration Points
The rule compiles `slicoss.c` into the final kernel or the `slicoss.ko` module. It aligns with the module name described in Kconfig.

## Risks
There is no separate object split, so all SLICOSS functionality must live in `slicoss.c` plus headers. Any future split would require updating this Makefile.

## Test and Build Signals
`make M=drivers/net/ethernet/alacritech` or an equivalent kernel build should produce `slicoss.o`/`slicoss.ko` when `CONFIG_SLICOSS=m`. No output is expected when the config is disabled.
