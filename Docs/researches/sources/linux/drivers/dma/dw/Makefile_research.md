# Research: sources/linux/drivers/dma/dw/Makefile

## Purpose
- Defines the object composition for the DesignWare AHB DMA core, platform binding, PCI binding, optional OF/ACPI helpers, and related DMAMUX support.
- Encodes the source-level split between shared controller logic and bus/firmware-specific wrappers.

## Important APIs/Data Structures
- `dw_dmac_core-y := core.o dw.o idma32.o` makes the common core object from the generic and Intel-specific backend helpers.
- `dw_dmac_core-$(CONFIG_ACPI) += acpi.o` conditionally adds ACPI translation support.
- `dw_dmac-y := platform.o` and `dw_dmac-$(CONFIG_OF) += of.o` build the platform wrapper and optional DT helper.
- `dw_dmac_pci-y := pci.o` builds the PCI wrapper, while `obj-$(CONFIG_RZN1_DMAMUX)` adds the separate DMAMUX driver.

## Control Flow
- Kbuild uses the enabled configuration symbols to decide whether to assemble the shared core object and which wrapper/helper objects to include.
- There is no runtime logic here; the file only governs compilation and linkage.

## Dependencies
- Depends on the Kconfig symbols defined in the sibling Kconfig file and on the referenced source files remaining in place.
- ACPI and OF helper inclusion are feature-gated independently of the transport wrappers.

## Integration Points
- Materializes the architecture described by the codebase: one shared DMAC core reused by both platform and PCI drivers, with optional firmware translation helpers.
- Ensures Intel-specific iDMA32 support is always part of the shared core object.

## Risks
- Object-list drift can break support for ACPI/OF helpers or backend variants without touching runtime code.
- Because `idma32.o` is always part of the core object, symbol or API changes there affect every DW DMAC build.

## Test/Build Signals
- Successful builds across combinations of `DW_DMAC`, `DW_DMAC_PCI`, `OF`, and `ACPI` are the main signal.
- Link failures mentioning missing helper symbols or duplicate definitions would point directly at this composition file.
