# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hdcp/Makefile

## Purpose
Adds the HDCP message transport object to the AMD Display Core build file list.

## Important APIs and Data Structures
- `HDCP_MSG` contains `hdcp_msg.o`.
- `AMD_DAL_HDCP_MSG` prefixes the object with `$(AMDDALPATH)/dc/hdcp/`.
- `AMD_DISPLAY_FILES += $(AMD_DAL_HDCP_MSG)` contributes the object to the broader display build.

## Control Flow
Make evaluation defines the object list, expands the path, then appends it to `AMD_DISPLAY_FILES`. There are no conditionals in this file.

## Dependencies
It depends on the outer AMD display make system defining `AMDDALPATH` and consuming `AMD_DISPLAY_FILES`.

## Integration Points
This is the build integration point for `hdcp_msg.c`, making `dc_process_hdcp_msg()` available to the Display Core link/HDCP stack.

## Risks
If the outer build changes object aggregation variables, this file would silently stop contributing HDCP message support. Additional HDCP source files would need explicit list additions.

## Test and Build Signals
A successful AMDGPU DC build should compile `dc/hdcp/hdcp_msg.o`. Link failures around `dc_process_hdcp_msg` would indicate this Makefile is not included or not contributing as expected.
