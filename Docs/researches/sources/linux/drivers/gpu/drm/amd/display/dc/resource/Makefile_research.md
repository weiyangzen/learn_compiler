# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/Makefile

## Purpose
This Makefile collects AMD Display Core resource-manager object files for DCE and DCN ASIC families and applies special compile flags for DCN42 FPU code.

## Important APIs/Data Structures
- DCE object groups include `RESOURCE_DCE60` under `CONFIG_DRM_AMD_DC_SI` and unconditional DCE80, DCE100, DCE110, DCE112, and DCE120 groups.
- DCN object groups are under `CONFIG_DRM_AMD_DC_FP` and include DCN10 through DCN42 variants.
- `AMD_DISPLAY_FILES += ...` appends each resource object path to the driver build.
- `resource_ccflags`, `resource_rcflags`, `CFLAGS_...`, and `CFLAGS_REMOVE_...` apply FPU flags to `dcn42_resource_fpu.o`.

## Control Flow
The build first includes legacy DCE resource objects, conditionally includes DCE60 for Southern Islands, then conditionally includes DCN resource objects when DC floating-point support is enabled. DCN42 has two objects and assigns FPU-specific compiler flags to the FPU source object.

## Dependencies
The file depends on top-level definitions of `AMDDALPATH`, `AMD_DISPLAY_FILES`, `CONFIG_DRM_AMD_DC_SI`, `CONFIG_DRM_AMD_DC_FP`, `CC_FLAGS_FPU`, and `CC_FLAGS_NO_FPU`. Listed objects must correspond to source files under `dc/resource/*`.

## Integration Points
Resource objects provide ASIC resource-pool creation, validation, and hardware component construction. The DCE100 resource file in this work item is included unconditionally through `RESOURCE_DCE100`.

## Risks
Object list omissions cause unresolved symbols for ASIC resource constructors. Incorrect config guards can include DCN code without required FP support or omit needed resource code. FPU flag mistakes on `dcn42_resource_fpu.o` can break kernel FPU safety or compilation.

## Test/Build Signals
Build signals include expected resource objects appearing in `AMD_DISPLAY_FILES`, no unresolved resource constructor symbols, and `dcn42_resource_fpu.o` compiling with FPU flags while non-FPU flags are removed.
