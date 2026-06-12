# Research: sources/linux/drivers/gpu/drm/amd/display/dc/irq/Makefile

## Purpose
This Makefile adds the AMD Display Core IRQ service objects to `AMD_DISPLAY_FILES`. It selects the common IRQ service and per-ASIC-generation IRQ service implementations for DCE and DCN families.

## Important APIs/Data Structures
The build variables are `IRQ`, `AMD_DAL_IRQ`, and one `IRQ_*`/`AMD_DAL_IRQ_*` pair per generation. Covered generations include DCE60, DCE80, DCE11, DCE12, DCN1, DCN2, DCN21, DCN201, DCN3, DCN302, DCN303, DCN31, DCN314, DCN315, DCN32, DCN35, DCN351, DCN36, DCN401, and DCN42. `CONFIG_DRM_AMD_DC_SI` gates DCE60.

## Control Flow
At build-file evaluation time, object names are prefixed with `$(AMDDALPATH)/dc/irq/...` and appended to `AMD_DISPLAY_FILES`. The only conditional path is DCE60 inclusion under Southern Islands support.

## Dependencies
It depends on the broader AMD display build system providing `AMDDALPATH`, `AMD_DISPLAY_FILES`, and kernel configuration symbols such as `CONFIG_DRM_AMD_DC_SI`.

## Integration Points
The Makefile connects generation-specific IRQ service sources to the AMD display driver build. The C files in this work item are some of the objects listed here.

## Risks
Missing a generation object prevents its IRQ service from being linked. Incorrect prefixes or variable names silently omit files from `AMD_DISPLAY_FILES`. DCE60 support depends on the SI config guard.

## Test/Build Signals
The primary signal is kernel/module build success for AMD DC configurations. Link failures for `dal_irq_service_*_create` or missing IRQ service symbols indicate object list problems.
