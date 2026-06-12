# Research: sources/linux/arch/loongarch/pci/Makefile

## Purpose
This Makefile selects the LoongArch PCI support objects to build, including optional ACPI-based host-bridge support.

## Important APIs/data structures
- `obj-y += pci.o`
- `obj-$(CONFIG_ACPI) += acpi.o`

## Control flow
- `pci.o` is always built for the LoongArch PCI layer.
- `acpi.o` is added only when ACPI support is enabled.

## Dependencies
- Linux Kbuild rules.
- Source implementations in `pci.c` and `acpi.c`.

## Integration points
- Wires the LoongArch PCI subsystem into the architecture build and gates ACPI root-bridge enumeration on `CONFIG_ACPI`.

## Risks
- Minimal file; misconfiguration would either omit ACPI support or fail to include mandatory PCI glue.

## Test/build signals
- Build signal: expected object list changes with `CONFIG_ACPI`.
