# Research: sources/linux/drivers/soc/fujitsu/Makefile

## Purpose
This Makefile connects the Fujitsu A64FX diagnostic driver object to the kernel build.

## Important APIs and Data Structures
The only build rule is `obj-$(CONFIG_A64FX_DIAG) += a64fx-diag.o`.

## Control Flow
When `CONFIG_A64FX_DIAG` is enabled, Kbuild includes `a64fx-diag.o`; otherwise no Fujitsu object is built from this directory.

## Dependencies
The Makefile depends on the Kconfig symbol defined in the sibling `Kconfig` file.

## Integration Points
It is the build integration point for `a64fx-diag.c` and the wider `drivers/soc` build.

## Risks
There is no fallback object or conditional grouping. If the Kconfig symbol is mis-set, the diagnostic ACPI driver is either omitted or built into unsupported configurations.

## Test and Build Signals
`make drivers/soc/fujitsu/` with `CONFIG_A64FX_DIAG=y` should produce `a64fx-diag.o`; with the symbol unset it should not.
