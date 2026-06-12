# Research: sources/linux/drivers/ntb/Makefile

## Purpose
This Makefile wires the NTB subsystem into the kernel build. It builds the core NTB framework, hardware/test subdirectories, optional transport client, and optional MSI support.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_NTB)`, `obj-$(CONFIG_NTB_TRANSPORT)`, `ntb-y`, and `ntb-$(CONFIG_NTB_MSI)`.

## Control Flow
When `CONFIG_NTB` is enabled, `ntb.o`, `hw/`, and `test/` are entered. `ntb.o` always includes `core.o`; if `CONFIG_NTB_MSI` is enabled, it also includes `msi.o`. When `CONFIG_NTB_TRANSPORT` is enabled, `ntb_transport.o` is built as a separate object/module.

## Dependencies
The Makefile depends on Kconfig symbols defined in `drivers/ntb/Kconfig` and subordinate Kconfig files.

## Integration Points
It connects the source-level framework in `core.c`, optional MSI support in `msi.c`, hardware drivers under `hw/`, tests under `test/`, and transport client code into Kbuild.

## Risks
The hardware and test directories are entered whenever `CONFIG_NTB` is enabled, so their own Makefiles/Kconfig symbols must correctly gate individual objects. `msi.o` is linked into `ntb.o`, not built independently.

## Test/Build Signals
Build checks should cover `CONFIG_NTB=n`, `CONFIG_NTB=m`, `CONFIG_NTB=y`, with and without `CONFIG_NTB_MSI`, plus `CONFIG_NTB_TRANSPORT=m/y`.
