# Research: sources/linux/drivers/xen/balloon.c

## Purpose
`balloon.c` implements Xen memory ballooning: returning guest pages to Xen, reclaiming pages from Xen, exposing ballooned pages to other Xen subsystems, and optionally hotplugging additional memory to satisfy balloon targets.

## Important APIs/data structures
Global `struct balloon_stats balloon_stats` tracks current, target, total, ballooned low/high, retry, and scheduling state. Ballooned pages are kept on `ballooned_pages` and counted as `NR_BALLOON_PAGES`. Exported APIs are `balloon_set_new_target()`, `xen_alloc_ballooned_pages()`, and `xen_free_ballooned_pages()`. The `balloon_thread` kthread processes target changes using `increase_reservation()` and `decrease_reservation()`.

## Control flow
Init computes current reservation, initializes stats, registers memory-hotplug callbacks/sysctl when enabled, adds extra memory regions to the balloon, starts the balloon thread, and initializes the xen-balloon device layer. The thread waits for target changes or retry timeouts. Positive credit retrieves ballooned pages and increases Xen reservation or reserves hotplug memory; negative credit allocates pages, scrubs and removes them from the reservation, and appends them to the balloon. `xen_alloc_ballooned_pages()` reserves unpopulated pages for grant/foreign mapping users, creating more ballooned pages if necessary. Late init waits for initial balloon-down completion on non-PV guests.

## Dependencies
The driver depends on Xen memory hypercalls and reservation helpers, page-to-machine mapping updates, memory hotplug, sysctl, kthread/freezer APIs, page allocator state, TLB flushing, highmem kmap flushing, and Xen feature/domain detection.

## Integration points
Xenstore/toolstack target changes reach this layer through `balloon_set_new_target()` and xen-balloon device code. Grant table, gntdev, unpopulated alloc, and foreign mapping paths can allocate ballooned pages. Memory hotplug integrates through `set_online_page_callback()` and memory notifiers.

## Risks
Accounting must keep `current_pages`, `target_pages`, `target_unpopulated`, and balloon list counts consistent across failures. Reservation decrease can pressure memory and must avoid OOM-prone allocations. PV p2m updates and VA mapping reset/update must match hypervisor state. Hotplug code deliberately unlocks `balloon_mutex` around memory add to avoid deadlock, creating retry-sensitive state. Initial balloon failure can panic after `balloon_boot_timeout`.

## Test/build signals
Build with `CONFIG_XEN_BALLOON` and with/without `CONFIG_XEN_BALLOON_MEMORY_HOTPLUG`. Runtime tests should cover balloon up/down, hotplug-unpopulated sysctl, grant-user page allocation/free, PV and HVM guests, extra memory regions, lowmem-only retrieval, memory pressure failures, retry cancellation, and initial balloon-down timeout.
