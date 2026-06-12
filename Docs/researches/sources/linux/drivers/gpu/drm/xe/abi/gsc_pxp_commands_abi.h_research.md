# Research: sources/linux/drivers/gpu/drm/xe/abi/gsc_pxp_commands_abi.h

## Purpose
This header defines Xe's firmware ABI for GSC PXP commands. It covers PXP client addressing, common headers, status codes, API versioning, packet size limits, HuC authentication, ARB session creation, and stream-key invalidation packets.

## Important APIs/data structures
`HECI_MEADDRESS_PXP` is the PXP HECI client ID. `PXP_APIVER()` builds API version values and `PXP_MAX_PACKET_SIZE` limits packet size. `enum pxp_status` lists common firmware status values. `struct pxp_cmd_header` carries API version, command ID, status, buffer length, stream ID, and extension data masks. Command IDs include invalidate stream key, init session, and new HuC auth. Packet structs define inputs and outputs for HuC auth, ARB session creation, and stream key invalidation.

## Control flow
Callers build a `pxp_cmd_header` with the proper API version and command ID, append command-specific input fields, submit through GSC/HECI, then parse status and output fields. Session commands set stream/session bits in `stream_id` or `ext_data` using the provided masks.

## Dependencies
The file depends on `<linux/sizes.h>`, `<linux/types.h>`, and kernel bit macros. It is transported via the GSC command header and HECI PXP client.

## Integration points
Xe PXP and HuC authentication code use this ABI to initialize protected sessions, authenticate HuC firmware, and invalidate stream keys.

## Risks
PXP status values carry platform/security state and must be mapped carefully. API version mismatches can reject commands. Session bitfields are easy to encode incorrectly. Packet sizes must respect the 64 KiB limit.

## Test/build signals
Build signals include Xe PXP/GSC code compiling. Runtime signals include HuC auth command success, PXP session init, invalidation completion, expected errors for not-ready or unsupported platform states, and correct handling of API-version failures.
