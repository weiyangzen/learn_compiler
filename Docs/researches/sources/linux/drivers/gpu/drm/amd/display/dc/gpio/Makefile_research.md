# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/Makefile

## Purpose
This Makefile lists the AMD Display Core GPIO component objects and ASIC-family GPIO factory/translator objects to include in `AMD_DISPLAY_FILES`.

## Important APIs/Data Structures
Object groups include common `GPIO`, `GPIO_DCE60`, `GPIO_DCE80`, `GPIO_DCE110`, `GPIO_DCE120`, `GPIO_DCN10`, `GPIO_DCN20`, `GPIO_DCN21`, `GPIO_DCN30`, `GPIO_DCN315`, `GPIO_DCN32`, `GPIO_DCN401`, and `GPIO_DCN42`. Each group is expanded with `AMDDALPATH`.

## Control Flow
The common GPIO objects are always appended. DCE60 is gated by `CONFIG_DRM_AMD_DC_SI`; other listed families are unconditional in this file. Each section appends a family-specific translate/factory pair to the global display object list.

## Dependencies
It depends on the parent AMD display build system defining `AMDDALPATH`, `AMD_DISPLAY_FILES`, and ASIC configuration symbols.

## Integration Points
The resulting objects provide hardware GPIO, DDC, HPD, generic pin, translation, and factory support to display resource initialization.

## Risks
Adding a new ASIC family requires both translate and factory objects here. Unconditional family entries must be valid for all supported build targets. DCE60 depends on SI support.

## Test/Build Signals
Build with SI enabled/disabled and with all supported DCN/DCE families. Link failures usually indicate a missing family object, bad path, or config-gating mismatch.
