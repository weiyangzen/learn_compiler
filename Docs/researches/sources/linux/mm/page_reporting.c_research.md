# Research: sources/linux/mm/page_reporting.c

## Purpose
`page_reporting.c` implements free page reporting for a single registered backend device. It batches free buddy pages into scatterlists, invokes the device report callback, and marks successfully reported pages so hosts/hypervisors or other devices can treat them as unused.

## Important APIs and Data Structures
- `page_reporting_order` is both an exported symbol and module parameter controlling the minimum order to report.
- `page_reporting_register()` and `page_reporting_unregister()` manage the singleton `page_reporting_dev_info`.
- `__page_reporting_notify()` schedules delayed work when eligible free pages appear.
- The worker state machine uses `PAGE_REPORTING_IDLE`, `PAGE_REPORTING_REQUESTED`, and `PAGE_REPORTING_ACTIVE`.
- `page_reporting_cycle()` fills, reports, drains, and rotates buddy free-list entries.

## Control Flow
Registration initializes the reporting order, delayed work, state, initial request, RCU device pointer, and static key. Free-page notifications set the state to requested and schedule delayed work after `PAGE_REPORTING_DELAY`. The worker allocates a scatterlist, iterates zones, skips zones below a watermark, scans free lists from `page_reporting_order` upward, isolates unreported pages, drops the zone lock to call `prdev->report()`, then drains pages back to buddy lists and sets `PageReported` on unchanged pages. Requests made during active processing reschedule another delayed pass.

## Dependencies
The file depends on buddy allocator internals, zone free areas, pageblock migratetypes, page isolation helpers, scatterlists, delayed work, RCU, static keys, kernel parameters, and exported page reporting device interfaces.

## Integration Points
`page_reporting_notify_free()` in the companion header gates hot-path free notifications. Drivers such as virtio-balloon-style page reporting providers register `page_reporting_dev_info` callbacks. Buddy free pages are temporarily isolated with `__isolate_free_page()` and restored with `__putback_isolated_page()`.

## Risks
Only one reporting device can be registered. The worker must drop and reacquire `zone->lock`, so it rotates list heads and revalidates list position carefully. Reporting errors prevent `PageReported` marking but still drain pages. Watermark checks avoid starving allocations. Incorrect order selection can reduce reporting efficiency or miss lower-order free pages.

## Test/Build Signals
Build coverage requires `CONFIG_PAGE_REPORTING`. Runtime signals include `Free page reporting enabled`, successful driver registration, changes to `page_reporting_order`, static key activation, and observable `PageReported` state on free pages. Error paths return `-EBUSY` for duplicate registration and skip marking pages when backend reporting fails.
