# Research: sources/linux/include/xen/balloon.h

## Purpose
This header declares Xen ballooning state and page allocation helpers used to adjust a guest's memory reservation.

## Important APIs/Data Structures
`struct balloon_stats` records current, target, low/high balloon, schedule delay, retry count, max schedule delay, and boot-time max page counts. `balloon_stats` is exported. APIs include `balloon_set_new_target`, `xen_alloc_ballooned_pages`, `xen_free_ballooned_pages`, and `xen_balloon_init`. `RETRY_UNLIMITED` defines unlimited retry behavior. When `CONFIG_XEN_BALLOON` is disabled, `xen_balloon_init` is a no-op.

## Control Flow
Balloon code updates `balloon_stats.target_pages`, schedules work with retry/delay policy, allocates or frees ballooned pages to move current pages toward the target, and exposes helper allocation APIs for other Xen subsystems needing ballooned pages.

## Dependencies
The header depends on Linux `struct page` and Xen balloon implementation code. The initialization API is conditional on `CONFIG_XEN_BALLOON`.

## Integration Points
It integrates Xen memory hotplug/balloon workers, sysfs or control-plane target changes, grant-table/page-allocation users, and boot-time memory accounting.

## Risks
Balloon targets and page counts must stay consistent with Xen's reservation state. Retry scheduling can run indefinitely with `RETRY_UNLIMITED`. Allocated ballooned pages must be returned with the matching free helper to avoid reservation leaks.

## Test/Build Signals
Build signals include compiling with balloon support enabled and disabled. Runtime signals include target changes affecting current page counts, successful ballooned page allocation/free cycles, and stable behavior under repeated memory pressure or failed reservation changes.
