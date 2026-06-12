# Research: sources/linux/drivers/acpi/numa/Makefile

## Purpose
This `Makefile` binds ACPI NUMA configuration symbols to the object files in the directory. It is the minimal build manifest for SRAT and HMAT support.

## Important APIs/Data Structures
There are no runtime APIs or data structures in this file. The important build mappings are:
- `obj-$(CONFIG_ACPI_NUMA) += srat.o`
- `obj-$(CONFIG_ACPI_HMAT) += hmat.o`

## Control Flow
The control flow is purely at build time. If `CONFIG_ACPI_NUMA=y`, the SRAT parser is compiled into the kernel. If `CONFIG_ACPI_HMAT=y`, the HMAT parser/reporter is additionally compiled.

Because `CONFIG_ACPI_HMAT` depends on `ACPI_NUMA` in `Kconfig`, this build graph reflects the source-level dependency that HMAT expects the SRAT/PXM/node mapping machinery to exist.

## Dependencies
The file depends on the Kconfig symbols defined in the sibling `Kconfig`.

It also reflects a runtime dependency chain: `hmat.o` depends on NUMA topology and PXM mappings produced by the SRAT path.

## Integration Points
This file is the build-time integration point for the ACPI NUMA directory with the rest of the kernel build system.

## Risks
The risk surface is small, but incorrect symbol wiring here would silently omit critical topology code from the build.

## Test/Build Signals
Successful object inclusion/exclusion under different config combinations is the relevant signal. A kernel built with `CONFIG_ACPI_NUMA` should contain `srat.o`; enabling `CONFIG_ACPI_HMAT` should additionally include `hmat.o`.
