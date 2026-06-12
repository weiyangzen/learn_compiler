# Research: sources/linux/include/linux/balloon.h

## Purpose
This header defines the common Linux memory balloon interface, especially the bookkeeping required for migration of inflated balloon pages through the movable-page migration framework.

## Important APIs/Data Structures
The key structure is `struct balloon_dev_info`, which tracks isolated pages, the balloon page list, an optional `migratepage` callback, and whether managed page counts should be adjusted. APIs include `balloon_page_alloc()`, enqueue/dequeue helpers for single pages and lists, and `balloon_devinfo_init()`.

## Control Flow
A balloon driver allocates pages, places them on the device's balloon list, and exposes them as movable/offline pages. Migration code can isolate pages by consulting page state and `page->private`; drivers must set or clear that pointer under the balloon page lock and list operations must remove pages under the same lock.

## Dependencies
It depends on pagemap, page flags, migration, GFP allocation, error helpers, and list primitives.

## Integration Points
Virtio-balloon, Xen ballooning, memory compaction, page migration, and memory accounting paths integrate through this interface.

## Risks
Race risks are high around lockless isolation scans, `page->private` lifetime, isolated-page accounting, and driver migration callbacks.

## Test/Build Signals
Signals include successful compile with balloon drivers, page migration under compaction, no list corruption during inflate/deflate, and correct managed page count behavior when configured.
