# Research: sources/linux/drivers/net/fddi/skfp/h/sba_def.h

## Purpose
This header defines constants for FDDI Synchronous Bandwidth Allocation and End Station Support. It provides resource identifiers, RAF command inputs, default allocation parameters, bounds, and optional full-SBA state/status constants.

## Important APIs/Data Structures
Always-visible constants include `PHYS`, `PERM_ADDR`, `SB_STATIC`, `MAX_PAYLOAD`, `PRIMARY_RING`, RAF/SBA input values such as `REQ_ALLOCATION`, `REPORT_RESP`, `CHANGE_RESP`, `TNEG`, `SB_STOP`, `SB_START`, `REPORT_TIMER`, `CHANGE_REQUIRED`, and `DEFAULT_OV`.

When `SBA` is enabled, the header adds SBA states (`SBA_STANDBY`, `SBA_ACTIVE`, `SBA_RECOVERY`, `SBA_REPORT`, `SBA_CHANGE`), sizing constants (`MAX_SESSIONS`, `MAX_NODES`), status values, and deallocation flags (`TX_CHANGE`, `PENDING`, `NONE`).

## Control Flow
The header has no runtime flow. `ess.c` uses `MAX_PAYLOAD`, `PRIMARY_RING`, `DEFAULT_OV`, and sync-bandwidth resource constants to validate and construct RAF allocation messages.

## Dependencies
It is a constants-only header and does not include other headers. It expects `NULL` may already be defined and supplies a fallback.

## Integration Points
`sba.h` includes this header for both ESS and full SBA structures. ESS validation in `process_bw_alloc()` uses `MAX_PAYLOAD`, allocation requests use `PRIMARY_RING`, and allocation retry logic defaults overhead to `DEFAULT_OV` when payload is requested without explicit overhead.

## Risks
Constants are part of the RAF/SBA protocol contract; changing them would break interoperability with SBA managers. `MAX_PAYLOAD` and `DEFAULT_OV` directly affect allocation acceptance and requested bandwidth. The `NULL` fallback is legacy C style and can conflict with pointer-typed expectations in modern code if included in unusual order.

## Test/Build Signals
Build both ESS-only and `SBA` configurations. Runtime validation should check rejection of payload over `MAX_PAYLOAD`, primary-ring-only RAF handling, default overhead insertion, and full-SBA state constants if allocator code is compiled.
