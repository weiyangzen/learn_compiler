# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_properties.c

## Purpose
This file reports fixed CSS hardware properties to callers through `ia_css_get_properties()`.

## Important APIs/Data Structures
`ia_css_get_properties(struct ia_css_properties *properties)` fills an `ia_css_properties` object. It sets `gdc_coord_one` from `gdc_get_unity(GDC0_ID)` scaled by `HRT_GDC_COORD_SCALE`, declares `l1_base_is_index = true`, and selects `IA_CSS_VAMEM_TYPE_2`.

## Control Flow
The function asserts that the destination pointer exists, computes the GDC unity coordinate in the truncated memory representation expected by CSS clients, then writes static property values.

## Dependencies
It depends on `ia_css_properties.h`, assertion support, CSS types, and `gdc_device.h` for GDC identity and coordinate scaling.

## Integration Points
The properties API is a small bridge from high-level AtomISP/CSS callers to low-level GDC and memory layout constants. Callers can size or interpret GDC/VAMEM data based on these returned values.

## Risks
The function assumes `GDC0_ID` is valid and that the coordinate scaling matches firmware expectations. There is no error return; bad hardware constants or a null pointer in non-assert builds would not be recoverable through the API.

## Test and Build Signals
Build signals include availability of GDC helpers and `struct ia_css_properties`. Runtime signals include stable property values, valid GDC coordinate scaling, and no assertion failures when CSS initialization queries properties.
