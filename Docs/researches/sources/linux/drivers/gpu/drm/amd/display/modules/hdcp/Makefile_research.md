# Research: sources/linux/drivers/gpu/drm/amd/display/modules/hdcp/Makefile

## Purpose
Adds the HDCP module objects to the AMD display build.

## Important APIs/data structures
Defines `HDCP` as `hdcp_ddc.o hdcp_log.o hdcp_psp.o hdcp.o hdcp1_execution.o hdcp1_transition.o hdcp2_execution.o hdcp2_transition.o`, prefixes them into `AMD_DAL_HDCP`, and appends them to `AMD_DISPLAY_FILES`.

## Control flow
When included by the parent make logic, this fragment expands the HDCP object list and contributes all HDCP transport, logging, PSP, top-level, and state-machine files to the display build.

## Dependencies
Depends on `AMDDALPATH`, `AMD_DISPLAY_FILES`, and the listed C files. The objects also depend on DRM HDCP helpers, DP helpers, PSP interfaces, and internal HDCP headers.

## Integration points
Links the HDCP top-level interface, HDCP 1.x and 2.x state machines, DDC transport, PSP operations, and logging into DC.

## Risks
The top-level files in this work item depend on transition, DDC, PSP, and log files not all listed for this research group. Removing any object from the Makefile can produce unresolved symbols or incomplete authentication behavior.

## Test/build signals
Successful build links all listed HDCP objects. Integration tests should exercise HDCP setup, display add/remove/update, HDCP 1.4 and 2.2 authentication, DP and HDMI paths, and teardown.
