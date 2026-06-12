# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_packet.h

## Purpose
Declares SR-IOV migration packet APIs for allocation, initialization, streaming, save setup, and descriptor processing.

## Important APIs/Data Structures
- Packet lifecycle: `xe_sriov_packet_alloc()`, `xe_sriov_packet_free()`, `xe_sriov_packet_init()`, `xe_sriov_packet_init_from_hdr()`.
- Stream I/O: `xe_sriov_packet_read_single()`, `xe_sriov_packet_write_single()`.
- Save/restore helpers: `xe_sriov_packet_save_init()`, `xe_sriov_packet_process_descriptor()`.

## Control Flow
The header exposes primitives used by migration read/write code; implementation handles header-first stream progression.

## Dependencies
Includes Linux types and forward-declares Xe device, packet, and packet type enum.

## Integration Points
Used by `xe_sriov_pf_migration.c` and `xe_sriov_pf_control.c` save initialization.

## Risks
Callers must hold the appropriate per-VF migration lock when using stream helpers because packet state is mutable.

## Test/Build Signals
Compiler checks declarations against packet and migration implementations.
