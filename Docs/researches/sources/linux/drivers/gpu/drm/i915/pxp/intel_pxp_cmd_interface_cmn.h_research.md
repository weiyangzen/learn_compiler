# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_cmd_interface_cmn.h

## Purpose
Defines common PXP firmware ABI pieces shared by API-specific command interface headers.

## Important APIs/data structures
`PXP_APIVER()` encodes major/minor API version. `enum pxp_status` lists firmware statuses the driver handles. `struct pxp_cmd_header` carries API version, command ID, status or stream ID, and payload length; bit definitions describe stream/session fields.

## Control flow
No executable control flow. Backend code writes the header before sending and inspects `status` in replies.

## Dependencies
Includes Linux types and bitfield macros used by included headers and C files.

## Integration points
Included by both API 4.2 and 4.3 interface headers, TEE backend, GSC-CS backend, and HuC auth code.

## Risks
The union field means producers and consumers must know whether a packet is input or output. Misinterpreting `status` as `stream_id` or vice versa would corrupt firmware commands.

## Test/build signals
Build validates common definitions. Runtime signals include platform config status handling, API version errors, and not-ready responses in backend logs.
