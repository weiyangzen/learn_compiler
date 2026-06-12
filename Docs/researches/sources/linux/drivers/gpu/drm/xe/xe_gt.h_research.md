# Research: sources/linux/drivers/gpu/drm/xe/xe_gt.h

## Purpose
`xe_gt.h` is the public GT interface and utility macro header. It provides engine iteration, engine instance masks, GT version helpers, reset helpers, lifecycle function declarations, and type predicates used throughout the Xe driver.

## Important APIs and Data Structures
Key macros include `for_each_hw_engine`, `RCS_INSTANCES`, `VCS_INSTANCES`, `VECS_INSTANCES`, `CCS_INSTANCES`, `GSCCS_INSTANCES`, `MAX_MEDIA_SLICES`, and `GT_VER`. Public functions cover allocation, early/full init, MMIO init, reset, suspend/resume, runtime PM, sanitization, default LRC recording, user-engine recording, hardware-engine lookup, and wedging. Inline helpers include `xe_fault_inject_gt_reset`, `xe_gt_wait_for_reset`, `xe_gt_reset`, `xe_gt_has_indirect_ring_state`, `xe_gt_is_main_type`, `xe_gt_is_media_type`, `xe_gt_is_usm_hwe`, and `xe_gt_recovery_pending`.

## Control Flow
The header enables callers to use synchronous reset as `xe_gt_reset_async` followed by `flush_work`, iterate initialized hardware engines, and branch on GT type or recovery state without needing implementation details from `xe_gt.c`.

## Dependencies
It includes Linux fault injection, DRM utility helpers, device types, SR-IOV VF helpers, and hardware-engine definitions. This makes it a broad public header and a common dependency for GT-adjacent modules.

## Integration Points
Almost every file in this work item includes or indirectly relies on `xe_gt.h`, especially CCS mode, GT init, MCR, debugfs, and SR-IOV PF config. The reset helper is used by sysfs/debugfs paths that need synchronous GT recovery.

## Risks
`for_each_hw_engine` assumes the `hw_engines` array and validity predicate are initialized. The synchronous reset helper returns whether work was flushed, not whether reset succeeded. `GT_VER` switches between media and graphics versions, so misuse on the wrong GT type can gate platform behavior incorrectly.

## Test and Build Signals
Compilation across many translation units validates this header. Fault-injection builds can exercise `xe_fault_inject_gt_reset`. Runtime coverage includes engine enumeration, CCS instance masks, and reset callers observing expected behavior.
