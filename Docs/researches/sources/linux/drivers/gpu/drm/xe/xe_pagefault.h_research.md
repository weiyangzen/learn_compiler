# Research: sources/linux/drivers/gpu/drm/xe/xe_pagefault.h

## Purpose
`xe_pagefault.h` declares the public consumer-side page fault API for initialization, GT reset handling, and producer fault submission.

## Important APIs/Data Structures
- `xe_pagefault_init(struct xe_device *xe)` initializes page fault queues/workqueue.
- `xe_pagefault_reset(struct xe_device *xe, struct xe_gt *gt)` squashes pending faults for a resetting GT.
- `xe_pagefault_handler(struct xe_device *xe, struct xe_pagefault *pf)` enqueues a fault for deferred service.
- The header forward-declares `xe_device`, `xe_gt`, and `xe_pagefault`.

## Control Flow
Device initialization calls the init helper after fuse/topology information is known. Fault producers call the handler when hardware or firmware reports a page fault. Reset code calls reset to prevent stale queued faults from being serviced against a reset GT.

## Dependencies
The header has no direct heavy includes; implementation depends on `xe_pagefault_types.h`, VM/USM, BO validation, and workqueue infrastructure.

## Integration Points
Implemented by `xe_pagefault.c`. Used by USM/page fault producers and GT reset handling.

## Risks
The handler is documented as reclaim-safe and IRQ/process-context safe, so implementations and callers must preserve non-blocking enqueue behavior. Producers must provide a fully populated `struct xe_pagefault`, including ack operations.

## Test/Build Signals
Compile coverage catches API drift across producers and device init. Runtime validation comes from fault enqueue/service and reset-squash behavior.
