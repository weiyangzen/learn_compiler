# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_packet.c

## Purpose
Implements SR-IOV VF migration packet allocation, stream read/write, descriptor/trailer generation, and descriptor compatibility validation.

## Important APIs/Data Structures
- `xe_sriov_packet_alloc()`/`free()` manage packet objects and payload backing storage.
- `xe_sriov_packet_init()` and `xe_sriov_packet_init_from_hdr()` initialize headers and payload buffers.
- `xe_sriov_packet_read_single()` and `xe_sriov_packet_write_single()` stream one packet through userspace buffers.
- `xe_sriov_packet_save_init()` initializes descriptor, trailer, and pending packet state for a save operation.
- `xe_sriov_packet_process_descriptor()` validates KLV metadata such as device id and revision id.

## Control Flow
Packets begin with `hdr_remaining` set to the packed header size. Reads prefer descriptor, then pending GT-produced packets, then trailer; each read copies header first, then payload, freeing completed packets. Writes allocate a pending packet, consume header bytes until complete, allocate backing storage based on type, then copy payload and submit completed packets to restore handling. Save initialization preloads descriptor and trailer packets under the per-VF migration mutex.

## Dependencies
Depends on Xe BO allocation for VRAM packet storage, KLV helpers, PF migration helpers, SR-IOV packet types, PF VF-id helpers, and userspace copy APIs.

## Integration Points
Used by device-level PF migration read/write paths and by GT-level migration producers/consumers. Descriptor/trailer packets frame the migration stream for debugfs userspace access.

## Risks
Protocol version mismatches, malformed KLV lengths, descriptor device mismatches, and partial user copies abort migration. VRAM packets allocate pinned BOs while other packets use `kvzalloc`; cleanup must match packet type. Per-VF mutex assertions are required for packet pointer selection.

## Test/Build Signals
Runtime validation includes save stream producing descriptor/data/trailer, restore stream accepting the same, descriptor mismatch rejection, and partial read/write behavior across header boundaries.
