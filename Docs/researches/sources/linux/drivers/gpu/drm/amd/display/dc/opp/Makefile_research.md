# Research: sources/linux/drivers/gpu/drm/amd/display/dc/opp/Makefile

## Purpose
This Makefile wires AMD Display Core Output Pixel Processor implementations into the driver build. It conditionally adds DCN10, DCN20, and DCN35 OPP object files when floating-point DC support is enabled.

## Important APIs/Data Structures
- `OPP_DCN10`, `OPP_DCN20`, and `OPP_DCN35` name the generation-specific object files.
- `AMD_DAL_OPP_DCN10`, `AMD_DAL_OPP_DCN20`, and `AMD_DAL_OPP_DCN35` prefix those object names with `$(AMDDALPATH)/dc/opp/<generation>/`.
- `AMD_DISPLAY_FILES` is appended with the generated object lists and is the integration variable consumed by the parent AMD display build.

## Control Flow
The only control flow is Kbuild conditional evaluation. If `CONFIG_DRM_AMD_DC_FP` is defined, the make rules append OPP objects for DCN10, DCN20, and DCN35 to `AMD_DISPLAY_FILES`; otherwise no OPP files from this directory are added here.

## Dependencies
The file depends on parent make variables `AMDDALPATH` and `AMD_DISPLAY_FILES`, and on Kconfig symbol `CONFIG_DRM_AMD_DC_FP`. It assumes the corresponding source files exist under `dc/opp/dcn10`, `dc/opp/dcn20`, and `dc/opp/dcn35`.

## Integration Points
This file integrates OPP implementations with the broader AMDGPU Display Core build. Parent Makefiles aggregate `AMD_DISPLAY_FILES` into the module object list, so adding or removing OPP generation support requires updating this file in step with resource constructors and register tables.

## Risks
Because all entries are inside the FP conditional, configurations without `CONFIG_DRM_AMD_DC_FP` will not compile these OPP implementations from this Makefile. Missing object entries for a supported ASIC generation can cause link failures when resource code references constructors, while stale entries can fail the build if source files are removed.

## Test/Build Signals
The primary signal is a successful AMDGPU kernel build with `CONFIG_DRM_AMD_DC_FP=y`. Link errors involving `dcn*_opp_construct` or missing object files point to Makefile integration issues.
