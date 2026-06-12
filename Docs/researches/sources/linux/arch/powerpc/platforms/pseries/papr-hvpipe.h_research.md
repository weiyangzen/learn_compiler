# Research: sources/linux/arch/powerpc/platforms/pseries/papr-hvpipe.h

## Purpose
Defines the small shared interface for the PAPR HVPIPE implementation, including migration action codes, per-source state, event payload layout, and size/return-code constants.

## Important APIs/data structures
- Constants: `HVPIPE_HMC_ID_MASK`, `HVPIPE_MAX_WRITE_BUFFER_SIZE`, `RTAS_HVPIPE_CLOSED`, `HVPIPE_HDR_LEN`.
- `enum hvpipe_migrate_action` with `HVPIPE_SUSPEND` and `HVPIPE_RESUME`.
- `struct hvpipe_source_info` used by the driver to track one active source handle.
- `struct hvpipe_event_buf` describing hypervisor-delivered event payloads.
- Declaration: `void hvpipe_migration_handler(int action);`

## Control flow
- Header only; runtime control flow lives in `papr-hvpipe.c`.

## Dependencies
- Depends on UAPI/header definitions for `struct papr_hvpipe_hdr` and kernel list/waitqueue types via inclusion context.

## Integration points
- Included by the HVPIPE driver and by mobility code needing to suspend/resume the feature.

## Risks
- Shared structures encode firmware-facing semantics, so layout changes would break event decoding or write-size validation.

## Test/build signals
- Successful compilation and consistent use across `papr-hvpipe.c` and `mobility.c`.
