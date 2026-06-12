# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/Makefile

## Purpose
This Makefile enumerates the AMD Display Core HWSS object files by hardware generation and appends them to `AMD_DISPLAY_FILES`. It controls which hardware sequencer sources are built for DCE and DCN families.

## Important APIs/Data Structures
The key variables are per-generation object lists such as `HWSS_DCE`, `HWSS_DCE100`, `HWSS_DCN31`, `HWSS_DCN401`, and `HWSS_DCN42`. Each list is converted to a path-prefixed variable like `AMD_DAL_HWSS_DCN401` using `$(addprefix $(AMDDALPATH)/dc/hwss/<generation>/,...)`, then appended to `AMD_DISPLAY_FILES`.

## Control Flow
Make conditional flow gates DCE6 support under `CONFIG_DRM_AMD_DC_SI` and all DCN-generation HWSS objects under `CONFIG_DRM_AMD_DC_FP`. DCE80, DCE, DCE100, DCE110, DCE112, and DCE120 are always listed in this file outside the DCN floating-point gate.

## Dependencies
It depends on the outer AMD display build system defining `AMDDALPATH`, `AMD_DISPLAY_FILES`, and Kconfig symbols such as `CONFIG_DRM_AMD_DC_SI` and `CONFIG_DRM_AMD_DC_FP`. It also depends on each named object having a matching source file in the corresponding generation directory.

## Integration Points
This file integrates HWSS implementation files into the kernel display driver build. It is the build-level connection between source files like `dce/dce_hwseq.c`, `dce100/dce100_hwseq.c`, and generation-specific DCN sequencers such as `dcn401_hwseq.o` and `dcn42_hwseq.o`.

## Risks
Adding a new HWSS source without updating the corresponding object list will silently exclude it from builds. Placing DCN objects outside `CONFIG_DRM_AMD_DC_FP` or DCE6 objects outside `CONFIG_DRM_AMD_DC_SI` could break unsupported configurations. Duplicate or stale object names would surface as build failures.

## Test/Build Signals
The direct signal is a kernel/display build that includes the expected object files for enabled Kconfig options. Useful checks include verifying `AMD_DISPLAY_FILES` expansion for SI and FP-enabled builds and confirming that new generation directories are represented by both `*_hwseq.o` and `*_init.o` where expected.
