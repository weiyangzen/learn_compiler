# Research: sources/linux/mm/kmemleak.c

## Purpose

`kmemleak.c` implements the kernel memory leak detector for dynamically allocated kernel objects. It tracks allocation/free callbacks, stores metadata for each live object, periodically scans memory for pointers to those objects, and reports old objects that remain allocated but cannot be reached from configured roots. It also exposes the `debugfs` control/reporting file used to trigger scans, clear reports, tune scanning, or disable the detector.

## Important APIs/Data Structures

- `struct kmemleak_object` is the central metadata record: object address, size, allocation stack in Stack Depot, allocation task, reference count, color/count state, checksum, scan areas, deletion state, and flags such as `OBJECT_ALLOCATED`, `OBJECT_REPORTED`, `OBJECT_NO_SCAN`, `OBJECT_PHYS`, and `OBJECT_PERCPU`.
- `struct kmemleak_scan_area` narrows scanning to selected subranges of an object.
- `object_list` is the global RCU-traversed list of tracked objects. `gray_list` holds objects proven reachable during one scan.
- `object_tree_root`, `object_phys_tree_root`, and `object_percpu_tree_root` are red-black trees used to map virtual, physical, and percpu pointers back to tracked objects.
- Public allocator integration APIs include `kmemleak_alloc()`, `kmemleak_alloc_percpu()`, `kmemleak_vmalloc()`, `kmemleak_free()`, `kmemleak_free_part()`, `kmemleak_free_percpu()`, `kmemleak_alloc_phys()`, `kmemleak_free_part_phys()`, and `kmemleak_ignore_phys()`.
- Annotation/control APIs include `kmemleak_not_leak()`, `kmemleak_transient_leak()`, `kmemleak_ignore()`, `kmemleak_ignore_percpu()`, `kmemleak_scan_area()`, `kmemleak_no_scan()`, and `kmemleak_update_trace()`.
- Locking is split between `kmemleak_lock`, per-object `object->lock`, `scan_mutex`, object `use_count`, and RCU callbacks.

## Control Flow

Allocation callbacks create a `kmemleak_object`, save an allocation trace, initialize color/reference state, insert it into the appropriate rb-tree, and append it to `object_list`. Free callbacks remove the object from the tree/list, clear `OBJECT_ALLOCATED`, and drop the final reference through RCU-safe cleanup.

Scanning uses a mark-and-sweep style algorithm. It clears per-object counts, scans root ranges such as kernel memory, task stacks, percpu areas, and tracked object scan areas, and treats values that look like pointers as references into tracked objects. Reachable objects become gray, are added to `gray_list`, and are recursively scanned. After `gray_list` drains, old white objects are reported as leaks with allocation stacks and a small hex dump.

The debugfs file paths flow through seq-file handlers for listing leaks and write handlers for commands such as `scan`, `clear`, `dump=<addr>`, `stack=on/off`, `scan=on/off`, and `scan=<secs>`. A background kthread can run periodic scans; cleanup and disable paths stop the thread, detach debugfs state, and release metadata.

## Dependencies

This file depends on core kernel containers and synchronization (`list_head`, `hlist`, rbtrees, RCU, raw spinlocks, mutexes, workqueues), Stack Depot and stack tracing for allocation origins, debugfs/seq_file for the user interface, scheduler/task-stack APIs for root scanning, percpu helpers, memblock and memory-hotplug hooks, KASAN tag stripping, KFENCE sizing, and slab caches for metadata allocation.

## Integration Points

Allocator and memory-management code call the exported `kmemleak_*` hooks as memory is allocated, freed, vmalloced, partially freed, or annotated. `debugfs` users interact with `/sys/kernel/debug/kmemleak`. Boot parameters and module parameters control startup behavior and verbosity. Memory hotplug and bootmem/memblock paths matter because objects can exist before slab caches and kthreads are fully initialized.

## Risks

Correctness depends on strict lock ordering: `scan_mutex` may nest into object locks and `kmemleak_lock`, while arbitrary object/lock nesting outside scans is unsafe. False positives are possible when objects are temporarily unreachable, contain encoded/compressed pointers, are too young, or have unregistered scan roots. False negatives are possible when ignored or no-scan objects contain real references. Internal metadata allocation failure disables or degrades tracking, and partial-free splitting must avoid overlapping rb-tree ranges.

## Test/Build Signals

Build coverage comes from `CONFIG_DEBUG_KMEMLEAK`, allocator hook compilation, debugfs support, and Stack Depot availability. Runtime signals include successful `kmemleak_init()`/`kmemleak_late_init()`, the scan kthread starting, debugfs command behavior, leak reports with allocation traces, and absence of fatal `kmemleak_stop()` warnings. Useful stress paths are kmalloc/kfree, vmalloc/vfree, percpu allocation, memblock partial frees, object annotations, and repeated manual `scan`/`clear` cycles.
