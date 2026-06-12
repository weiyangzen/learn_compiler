# Research: sources/linux/drivers/gpu/drm/panthor/panthor_fw.h

## Purpose
Defines the host-visible CSF firmware ABI structures, bit fields, req/ack update helpers, and public firmware-management APIs for Panthor.

## Important APIs and Data Structures
The header defines maximum CSG and CS counts, ringbuffer input/output interfaces, CS control/input/output interfaces, CSG control/input/output interfaces, global control/input/output interfaces, halt statuses, and wrapper structs `panthor_fw_cs_iface`, `panthor_fw_csg_iface`, and `panthor_fw_global_iface`. It declares macros for CS state/event bits, CSG state/event bits, global control/event bits, timer encoding, endpoint requests, exception extraction, and wait/block status fields. `panthor_fw_toggle_reqs()`, `panthor_fw_update_reqs()`, and `panthor_fw_update_reqs64()` safely modify shared req fields under spinlocks.

## Control Flow
Firmware communication uses a req/ack toggle protocol: host-side input fields are changed relative to firmware output ack fields, then a doorbell is rung. The helper macros protect concurrent updates from scheduler and interrupt contexts. Inline suspend/resume map to pre/post reset calls.

## Dependencies
Depends on Linux integer types and Panthor device/kernel BO/VM forward declarations. The helper macros assume interface input/output memory is CPU-addressable and that spinlocks are initialized by `panthor_fw.c`.

## Integration Points
Included by firmware implementation and by scheduler/heap/group code that manipulates CS, CSG, global, ringbuffer, suspend-buffer, and endpoint interfaces. Public functions provide interface lookup, ack waits, CSG doorbells, firmware-owned VM access, and firmware memory allocation for queues.

## Risks
The structures mirror firmware shared memory ABI; field layout, size, and bit definitions must match firmware exactly. Req registers live in write-combined or uncached shared sections, so cmpxchg is avoided and spinlock-protected read/modify/write is required. Version-dependent endpoint request width requires callers to use provided helpers rather than reading fields directly.

## Test and Build Signals
Build signal is successful use by firmware and scheduler code. Runtime validation includes firmware interface version detection, successful CSG/CS event handshakes, queue ringbuffer operation, endpoint allocation, and ack waits without timeouts.
