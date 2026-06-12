# Research: sources/linux/include/linux/idr.h

## Purpose
This header defines the IDR and IDA allocation APIs. IDR maps small integer IDs to pointers using a radix-tree-backed implementation, while IDA allocates integer IDs without pointer storage using xarray-backed state.

## Important APIs/Data Structures
`struct idr` contains `idr_rt`, `idr_base`, and cyclic allocation cursor `idr_next`. Initialization macros include `IDR_INIT_BASE`, `IDR_INIT`, and `DEFINE_IDR`; dynamic initialization uses `idr_init_base()` and `idr_init()`. Allocation and lookup APIs include `idr_alloc()`, `idr_alloc_u32()`, `idr_alloc_cyclic()`, `idr_find()`, `idr_remove()`, `idr_replace()`, `idr_for_each()`, `idr_get_next()`, and `idr_destroy()`. Iterator macros include `idr_for_each_entry()` and unsigned-long variants. `struct ida` wraps an `xarray`; APIs include `ida_alloc_range()`, `ida_alloc()`, `ida_alloc_min()`, `ida_alloc_max()`, `ida_free()`, `ida_destroy()`, and `ida_find_first_range()`.

## Control Flow
IDR users initialize an IDR, optionally preload memory with `idr_preload()`, lock around modifications if needed, allocate IDs, perform lookup/removal/replacement, iterate entries, and destroy the tree at teardown. IDA users initialize an allocator, call range-specific allocation helpers, free IDs, and destroy the xarray.

## Dependencies
The header includes `linux/radix-tree.h`, `linux/gfp.h`, `linux/percpu.h`, and `linux/cleanup.h`. It maps locking helpers to xarray/radix-tree locks and uses radix-tree preload infrastructure. IDA depends on xarray allocation flags.

## Integration Points
Many kernel subsystems use IDR/IDA for device minors, object handles, request IDs, namespace-local indexes, and ID-to-pointer registries. The cleanup-class wrapper `DEFINE_CLASS(idr_alloc, ...)` integrates with scope-based cleanup for allocated IDs.

## Risks
`idr_find()` may be used locklessly under RCU, but object lifetime remains the caller's responsibility. Modifications require external synchronization appropriate to the subsystem. IDs must be removed before freeing pointed-to objects, and callers must not confuse `idr_base` offsets with externally visible IDs. IDA does not store pointers, so it cannot be used for lookup. `idr_is_empty()` behavior should be read carefully because the comment says true when IDs are allocated, but the code returns empty-state information.

## Test/Build Signals
Build signals are broad because IDR/IDA are common infrastructure. Focused tests should cover allocation ranges, cyclic cursor behavior, replacement, iteration, RCU lookup patterns, preload pairing with `idr_preload_end()`, IDA max/min boundaries, and cleanup after allocation failures.
