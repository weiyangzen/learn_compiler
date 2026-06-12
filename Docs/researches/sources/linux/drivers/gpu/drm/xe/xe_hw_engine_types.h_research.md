# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine_types.h

## Purpose
`xe_hw_engine_types.h` defines the core hardware engine class, ID, per-class scheduling, engine instance, and snapshot types used throughout Xe.

## Important APIs/Data Structures
- `enum xe_engine_class` defines render, video decode, video enhance, copy, other, compute, and max classes.
- `enum xe_hw_engine_id` enumerates physical engine IDs and masks for RCS, BCS, VCS, VECS, CCS, and GSCCS engines.
- `XE_HW_ENGINE_MAX_INSTANCE` caps per-class instance arrays.
- `struct xe_hw_engine_class_intf` stores current and default scheduler properties: job timeout, timeslice, preempt timeout, and min/max values.
- `struct xe_hw_engine` stores GT pointer, name, class, physical/logical instances, IRQ offset, MMIO base, register state, force-wake domain, HWSP, execlist port, fence IRQ, optional IRQ handler, engine ID, class interface, OA unit, and engine group.
- `struct xe_hw_engine_snapshot` stores identity, force-wake state, MMIO base, and reservation status for diagnostics.

## Control Flow
- Engine init fills `struct xe_hw_engine` from static metadata and platform discovery.
- Sysfs and scheduler code read/write `xe_hw_engine_class_intf`.
- IRQ and submission code use engine fields for MMIO, force wake, fence signaling, and backend-specific behavior.
- Snapshot capture stores selected fields for later print/coredump use.

## Dependencies
- Includes force-wake, LRC, and register save/restore types.
- Forward-declares BO, execlist port, and GT structures.

## Integration Points
- Used by hardware engine initialization, scheduler property sysfs, submission backends, debug/devcoredump, IRQ handling, and hardware engine grouping.
- Engine class and ID enums bridge hardware topology, UAPI class mapping, and per-platform engine masks.

## Risks
- Enum ordering is ABI-adjacent internally because masks and static engine tables depend on it.
- `XE_HW_ENGINE_MAX_INSTANCE` is noted as a FIXME and affects parallel scratch and per-instance arrays elsewhere.
- Snapshot stores a live `hwe` pointer, so lifetime assumptions matter when freeing or printing snapshots.

## Test/Build Signals
- Build validation is broad because these types are included by many Xe modules.
- Runtime validation includes correct engine masks, logical instance numbering, sysfs properties per class, and accurate debug snapshots.
