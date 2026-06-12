# Research: sources/gcc/libgomp/config/linux/affinity.c

## Purpose
This file implements Linux-specific CPU affinity handling and OpenMP place construction using `pthread_*affinity_np`, `cpu_set_t`, and Linux topology/sysfs discovery.

## Important APIs/Data Structures
It provides the full affinity API: `gomp_init_affinity`, `gomp_init_thread_affinity`, place allocation/manipulation helpers, `gomp_affinity_init_level`, `omp_get_place_num_procs`, `omp_get_place_proc_ids`, and `gomp_display_affinity_place`. The main data representation is variable-sized `cpu_set_t` blobs stored in `gomp_places_list`.

## Control Flow
Initialization ensures a place list exists, binds the current thread to the first place, and records place-partition metadata. Place construction either walks `/sys/devices/system/cpu/.../topology` and cache-sharing files or enumerates NUMA node CPU lists, pruning unavailable CPUs from a copy of the process affinity mask as it goes. Final formatting or query functions then inspect the stored `cpu_set_t` objects.

## Dependencies
It depends on `libgomp.h`, `proc.h`, Linux `pthread_setaffinity_np`/`pthread_attr_setaffinity_np`, `CPU_*` macros, process affinity state captured elsewhere in libgomp, and Linux sysfs topology files.

## Integration Points
This file is the concrete backend consumed by `affinity-fmt.c` and generic affinity parsing code on Linux hosts. It replaces the generic stub in `../../affinity.c`, which is included only for shared trailing helpers/aliases.

## Risks
The implementation is tightly coupled to Linux sysfs topology naming and to the current process affinity mask. Partial sysfs visibility or unusual topology files can reduce or invalidate the constructed place list.

## Test/Build Signals
Signals include successful binding through `pthread_*affinity_np`, correct place generation for cores/sockets/caches/NUMA nodes, and accurate place formatting/query results under constrained CPU masks.
