# Research: sources/linux/drivers/gpu/drm/xe/xe_pxp_submit.h

## Purpose
Declares PXP submission helper APIs used by the main PXP lifecycle implementation.

## Important APIs/Data Structures
- Execution resource management: `xe_pxp_allocate_execution_resources()`, `xe_pxp_destroy_execution_resources()`.
- Firmware/hardware operations: `xe_pxp_submit_session_init()`, `xe_pxp_submit_session_termination()`.
- The header forward-declares `xe_pxp` and `xe_pxp_gsc_client_resources`.

## Control Flow
No implementation is present; consumers call these helpers from PXP init, activation, termination, and invalidation paths.

## Dependencies
Depends only on Linux type definitions and forward declarations.

## Integration Points
Included by `xe_pxp.c` and implemented by `xe_pxp_submit.c`.

## Risks
The implementation also exposes `xe_pxp_submit_session_invalidation()` but it is not declared here in this source snapshot, so call sites depending on that symbol need a visible declaration from another path or will rely on compiler diagnostics.

## Test/Build Signals
Compiler coverage verifies declarations for the exported helper set used by `xe_pxp.c`.
