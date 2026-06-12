# Research: sources/gcc/libgomp/config/gcn/allocator.c

## Purpose
This file specializes the generic OpenMP allocator layer for AMD GCN by routing low-latency allocations into LDS-backed heap space and leaving other supported spaces on the device's ordinary allocator.

## Important APIs/Data Structures
Local helpers are `gcn_memspace_alloc`, `gcn_memspace_calloc`, `gcn_memspace_free`, `gcn_memspace_realloc`, and `gcn_memspace_validate`. It instantiates the low-latency heap template from `../../basic-allocator.c` under the `__gcn_lowlat_*` prefix, then includes `../../allocator.c`.

## Control Flow
Requests for `omp_low_lat_mem_space` go to the LDS heap rooted at `GCN_LOWLAT_HEAP`; unsupported nonstandard memspaces return `NULL`; ordinary predefined memspaces fall back to `malloc`/`calloc`/`realloc`. Validation rejects low-latency allocations when access is `omp_atv_all`, and `OMP_LOW_LAT_MEM_ALLOC_INVALID` disables the default low-latency predefined allocator because its implied access policy conflicts with LDS visibility.

## Dependencies
It depends on `libgomp.h`, GCN address-space casts, the basic allocator template, and the generic allocator core.

## Integration Points
GCN kernel setup in `team.c` initializes the LDS low-latency heap that this file uses. All higher-level OpenMP allocator APIs then flow through the included generic allocator with these `MEMSPACE_*` overrides.

## Risks
LDS memory is team-local, so exposing it with the wrong access traits would violate visibility assumptions. Because the low-latency heap is reset at kernel boundaries, pointers from this memspace are inherently ephemeral.

## Test/Build Signals
Signals include successful low-latency allocation inside a team, rejection of unsupported nonstandard memspaces, and correct interaction between LDS allocations and generic allocator metadata.
