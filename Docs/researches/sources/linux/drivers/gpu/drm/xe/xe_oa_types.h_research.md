# Research: sources/linux/drivers/gpu/drm/xe/xe_oa_types.h

## Purpose
`xe_oa_types.h` defines the shared state model for Xe OA formats, hardware OA units, per-GT OA state, device-level OA config state, OA buffers, and open OA streams.

## Important APIs/Data Structures
- `enum xe_oa_format_name` enumerates supported report formats across Gen12, DG2, MTL, OAM, and Xe2+ PEC formats.
- `struct xe_oa_format` describes report encoding: counter select, size, UAPI type, header width, counter size, and BC report.
- `struct xe_oa_regs` groups the register set for an OA unit.
- `struct xe_oa_unit` represents one hardware OA unit, its GT, type, registers, attached engine count, and exclusive stream.
- `struct xe_oa_gt` stores per-GT OA lock and OA unit array.
- `struct xe_oa` stores device-level metrics sysfs/IDR/locks, format table, format mask, and assigned unit ids.
- `struct xe_oa_buffer` stores backing BO, CPU mapping, circular head/tail state, spinlock, and effective circular size.
- `struct xe_oa_stream` stores all per-FD stream state, including exec queues, config references, timer/wait queue, syncs, forcewake, and last fence.

## Control Flow
`xe_oa.c` allocates and initializes `xe_oa` at device probe, `xe_oa_gt`/`xe_oa_unit` per GT, and `xe_oa_stream` per opened FD. OA buffer state is updated by timer/read paths under `ptr_lock`, while stream operations are serialized by `stream_lock` and stream creation/destruction by `gt_lock`.

## Dependencies
The header uses Linux bitops, IDR, mutexes, UAPI OA definitions, register definitions, and hardware-engine types. It forward-declares DRM sync objects.

## Integration Points
Used primarily by `xe_oa.c`, included through `xe_oa.h`, and embedded in GT/device structures elsewhere in the driver.

## Risks
The stream structure carries several independent lifetimes: BO mapping, config krefs, exec queue refs, sync arrays, forcewake/runtime PM, and fences. OA unit exclusivity must be respected through `exclusive_stream`. Buffer head/tail fields are shared between timer/read paths and require the spinlock.

## Test/Build Signals
Compile coverage catches type/layout drift. Runtime OA stream creation, mmap/read/poll, config reconfiguration, and release paths exercise the lifetimes encoded here.
