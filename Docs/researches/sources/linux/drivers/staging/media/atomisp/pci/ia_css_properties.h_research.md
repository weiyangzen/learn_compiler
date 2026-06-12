# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_properties.h

## Purpose
This header exposes a small hardware-property query API for CSS platform characteristics.

## Important APIs/Data Structures
`struct ia_css_properties` reports `gdc_coord_one`, whether the L1 page base is an index, and the active `ia_css_vamem_type`. The API is `ia_css_get_properties()`.

## Control Flow
Callers provide a properties struct and the implementation fills it with platform-specific constants.

## Dependencies
It includes `type_support.h` for `bool` and `ia_css_types.h` for `enum ia_css_vamem_type`.

## Integration Points
Higher-level configuration code can adapt GDC coordinate scaling, MMU page base handling, and VAMEM table programming based on these returned properties.

## Risks
Wrong platform properties cause subtle math and memory-programming errors. Since this is a query interface, callers may incorrectly cache values across hardware variants.

## Test/Build Signals
Build validates type visibility. Runtime validation comes from platform-specific initialization and successful GDC/MMU/VAMEM behavior.
