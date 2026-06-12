# Research: sources/linux/kernel/time/namespace_vdso.c

## Purpose
`namespace_vdso.c` implements VDSO support for time namespaces. It allocates a per-namespace VVAR page, fills it with namespace clock offsets, freezes offsets at first entry, and zaps VVAR mappings when a task joins a time namespace so userspace refaults the correct layout.

## Important APIs/Data Structures
Important functions are `find_timens_vvar_page()`, `timens_commit()`, `timens_vdso_alloc_vvar_page()`, and `timens_vdso_free_vvar_page()`. Internal helpers include `offset_from_ts()`, `timens_setup_vdso_clock_data()`, `timens_set_vvar_page()`, and `vdso_join_timens()`. The data written is `struct vdso_time_data` containing `struct vdso_clock` entries with `VDSO_CLOCKMODE_TIMENS` and per-clock offsets.

## Control Flow
When a namespace is allocated, `timens_vdso_alloc_vvar_page()` allocates a zeroed page. On namespace entry/fork, `timens_commit()` calls `timens_set_vvar_page()` and `vdso_join_timens()`. The first non-init task entering a namespace takes `timens_offset_lock`, marks offsets frozen, maps the allocated page with namespace offsets for monotonic, raw monotonic, coarse monotonic, boottime, and boottime alarm, and repeats for auxiliary clocks when enabled. Then `vdso_join_timens()` scans the task mm and zaps the VVAR special mapping so the next userspace VDSO access refaults with the time namespace ordering.

## Dependencies
The file depends on mm/VMA iteration, special VVAR mapping APIs, VDSO datastore structures, clocksource VDSO constants, time namespace structures, and `timens_offset_lock` from `namespace_internal.h`.

## Integration Points
`namespace.c` calls allocation/free during namespace lifecycle and `timens_commit()` when a task enters its child time namespace. The VDSO fault path calls `find_timens_vvar_page()` to obtain the namespace-specific page for current-mm faults.

## Risks
Remote VVAR access is rejected with a warning and returns `NULL`; this relies on special mapping protections to prevent unexpected access paths. Offsets must be frozen before filling the page to keep proc writes from racing with visible VDSO state. Zapping the VVAR mapping requires `mmap_read_lock()` and must target only the VDSO VVAR special mapping.

## Test/Build Signals
This file is built under `CONFIG_TIME_NS_VDSO`. Runtime signals include correct VDSO time offsets after entering a time namespace, denied offset writes after commit, absence of remote VVAR faults, and correct behavior with auxiliary clock data when `CONFIG_POSIX_AUX_CLOCKS` is enabled.
