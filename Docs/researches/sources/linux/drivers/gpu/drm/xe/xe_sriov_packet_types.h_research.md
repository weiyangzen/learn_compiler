# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_packet_types.h

## Purpose
Defines the SR-IOV VF migration packet protocol structures and packet type enum.

## Important APIs/Data Structures
- `enum xe_sriov_packet_type` identifies descriptor, trailer, GGTT, MMIO, GuC, and VRAM packets.
- `struct xe_sriov_packet_hdr` is a packed stream header with version, type, tile/GT ids, flags, offset, and size.
- `struct xe_sriov_packet` stores device pointer, payload pointer, remaining byte counters, backing BO or buffer, and header.

## Control Flow
No functions are present; stream code updates `hdr_remaining` and `remaining` as user reads/writes progress.

## Dependencies
Includes Linux types and forward-declares BO through the union member use.

## Integration Points
Shared by packet streaming, PF migration, and GT migration producers/consumers.

## Risks
The packed header is a protocol ABI; field order/size changes would break migration stream compatibility. Type 0 is intentionally skipped to catch uninitialized data.

## Test/Build Signals
Compiler coverage validates struct users. Runtime migration tests verify packet header parsing and payload routing.
