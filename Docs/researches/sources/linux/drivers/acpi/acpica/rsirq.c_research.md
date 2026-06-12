# Research: sources/linux/drivers/acpi/acpica/rsirq.c

## Purpose
`rsirq.c` defines conversion metadata for IRQ-related resource descriptors: legacy IRQ, extended IRQ, DMA, and fixed DMA. It handles both bitmask-based small descriptors and large descriptors with explicit interrupt arrays.

## Important APIs/Data Structures
- `acpi_rs_get_irq` and `acpi_rs_set_irq`: special-case tables for the small IRQ descriptor.
- `acpi_rs_convert_ext_irq`, `acpi_rs_convert_dma`, `acpi_rs_convert_fixed_dma`: generic conversion tables.
- Uses opcode forms like `ACPI_RSC_BITMASK16`, `ACPI_RSC_BITMASK`, `ACPI_RSC_COUNT`, `ACPI_RSC_SOURCEX`, and flag-bit pack/unpack operations.
- Works with `struct acpi_resource_irq`, `struct acpi_resource_extended_irq`, `struct acpi_resource_dma`, and `struct acpi_resource_fixed_dma`.

## Control Flow
- IRQ decode expands the 16-bit AML mask into an interrupt list, sets a default edge-sensitive mode, reads descriptor length, and only decodes the optional flags byte when present.
- IRQ encode starts from the full 3-byte form, packs the interrupt list into a bitmask, sets flags, and conditionally shrinks to the no-flags 2-byte form if descriptor length or default flag values permit it.
- Extended IRQ conversion copies flags, counts the interrupt table, moves the 32-bit interrupt array, and uses `ACPI_RSC_SOURCEX` for the trailing optional resource source.
- DMA and fixed DMA are pure table-driven flag and field copies.

## Dependencies
- Bitmask expansion and packing rely on helpers in `rsutils.c`.
- Generic execution is handled by `rsmisc.c`; dispatch registration is in `rsinfo.c`.
- Size calculations in `rscalc.c` mirror the optional-length behavior defined here.

## Integration Points
- Used by `rslist.c` and `rscreate.c` for AML/resource conversion.
- Debug dump tables in `rsdumpinfo.c` and dump execution in `rsdump.c` present the resulting structures.
- Public `_CRS`, `_PRS`, and `_AEI` accessors in `rsxface.c` expose the decoded forms to callers.

## Risks
- The IRQ short-form optimization assumes default polarity/trigger/share settings are safe to omit; mismatches here would change serialized AML semantics.
- Extended IRQ count and optional source handling depend on tightly coupled sizing logic in `rscalc.c`.
- Historical validation checks for illegal flag combinations exist only in a disabled `#if 0` block in `rsmisc.c`, so this file does not enforce those semantic constraints directly.

## Test/Build Signals
- Built unconditionally within `ACPI_RESOURCES`.
- No self-tests appear; key runtime signals are successful mask expansion, correct descriptor-length selection, and valid AML validation after serialization.
