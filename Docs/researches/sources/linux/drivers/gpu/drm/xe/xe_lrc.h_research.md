# Research: sources/linux/drivers/gpu/drm/xe/xe_lrc.h

## Purpose
`xe_lrc.h` declares the Logical Ring Context API used by execution queues, GT setup, debugging, snapshots, seqno fences, and utilization accounting.

## Important APIs/Data Structures
The header defines `struct xe_lrc_snapshot`, scratch offsets in PPHWSP, WA BB size, and LRC creation flags for runalone, PXP, user context, and disabling a state-cache perf fix. It declares APIs for create/destroy/refcounting, size queries, ring state, context register access, descriptors, seqno addresses/fences, parallel submission area, default LRC debug/lookup, HWE state emission, priority, snapshots, timestamp addresses/values, and WA BB setup.

## Control Flow
Consumers allocate with `xe_lrc_create()`, retain and release through `xe_lrc_get()`/`xe_lrc_put()`, write commands into the ring, update tail/head as submissions progress, and use seqno fence helpers for completion tracking. Debug paths capture snapshots and later print/free them.

## Dependencies
The header includes `<linux/types.h>` and `xe_lrc_types.h`, and forward-declares DRM printer, batch buffer, device, exec queue, GT, hardware engine, VM, and engine-priority types.

## Integration Points
Exec queue code, ring ops, GT default LRC setup, memirq, VM, PXP, and debug code include this header. `xe_lrc_types.h` provides the concrete LRC layout for inline refcount helpers.

## Risks
Many APIs assume the LRC is already initialized and mapped. Ring size is fixed by `xe_lrc_ring_size()` to 16 KiB for standard callers, but `xe_lrc_create()` accepts an explicit ring size and the implementation assumes power-of-two wrap behavior.

## Test/Build Signals
Builds should verify all declared symbols are provided by `xe_lrc.c`. Runtime signals include correct descriptor programming, successful seqno fence initialization, and meaningful snapshot dumps after GPU hangs.
