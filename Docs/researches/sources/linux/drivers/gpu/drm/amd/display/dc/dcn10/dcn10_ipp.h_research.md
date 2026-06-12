# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.h

## Purpose
This header defines DCN10-family input pixel processor register lists, masks, wrapper structure, and constructors.

## Important APIs/Data Structures
Key macros are `TO_DCN10_IPP`, `IPP_REG_LIST_DCN`, `IPP_REG_LIST_DCN10`, `IPP_REG_LIST_DCN20`, `IPP_REG_LIST_DCN201`, and matching mask/shift lists. `struct dcn10_ipp_registers` stores cursor and CNVC format registers. `struct dcn10_ipp_shift` and `struct dcn10_ipp_mask` store bit metadata. `struct dcn10_ipp` extends `struct input_pixel_processor` and keeps cached cursor attributes.

## Control Flow
No runtime code is present. Resource files expand the register and mask lists for different generations, then pass those tables to constructors.

## Dependencies
It depends on `ipp.h` and on ASIC register symbols made available where the macros are expanded. It uses `container_of` through `TO_DCN10_IPP`.

## Integration Points
The header bridges generic IPP resources with generation-specific CNVC and cursor register naming. DCN10, DCN20, and DCN201 can share the same wrapper while differing in cursor register prefixes and available fields.

## Risks
Register naming differs subtly between generations, for example `CURSOR_SETTINS` versus `CURSOR_SETTINGS` and `CURSOR0_` prefixes. Incorrect macro selection will program the wrong addresses or fail to compile. The manual 2x magnify mask must match hardware definitions.

## Test/Build Signals
Compile-time table expansion is the first signal. Runtime validation should cover cursor address, size, position, hotspot, magnification, format bypass, alpha, and output floating-point behavior on each generation using this header.
