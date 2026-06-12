# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_local_data.h

## Purpose
This header implements a small user-space task-local data allocator backed by a BPF task local storage map. It provides static and dynamic key creation, lazy per-thread data allocation, BPF map registration of user pointers and metadata, and optional pthread-based cleanup on thread exit.

## Important APIs/data structures
Important types are `tld_key_t`, `struct tld_metadata`, `struct tld_meta_u`, `struct tld_data_u`, and `struct tld_map_value`. Public-facing APIs/macros are `TLD_DEFINE_KEY`, `tld_create_key()`, `tld_key_is_err()`, `tld_key_err_or_zero()`, `tld_get_data()`, and `tld_free()`. Internal helpers include `__tld_init_meta_p()`, `__tld_init_data_p()`, and `__tld_create_key()`.

## Control flow
Metadata is allocated once per process with `aligned_alloc` and an atomic compare-exchange. Static keys are created by constructor functions emitted by `TLD_DEFINE_KEY`; dynamic keys call the same internal allocator with dynamic-space limits. On first `tld_get_data()`, the current thread opens a pidfd for itself, allocates aligned data storage, computes a page-aligned map value and offset, updates the BPF map, and caches the thread-local pointer. `tld_free()` releases the per-thread allocation.

## Dependencies
Dependencies include C11 atomics, Linux `pidfd_open` syscall, libbpf `bpf_map_update_elem`, optional pthread destructors, page-size alignment, and BPF-side metadata expectations from `task_local_data.bpf.h`.

## Integration points
The header bridges user-space task-local allocations to BPF task local storage by storing page-aligned user pointer metadata in a map keyed by pidfd. BPF programs can later fetch keys by name and access the registered user data.

## Risks
Options must be consistent across translation units, as the header uses weak globals. Memory must fit within one page constraints, and dynamic/static allocation limits can return negative key offsets. Without `TLD_FREE_DATA_ON_THREAD_EXIT`, callers must remember to call `tld_free()` on thread exit.

## Test/build signals
Build signals include successful inclusion with or without pthread cleanup and consistent BPF-side struct definitions. Runtime signals are successful key creation, non-NULL `tld_get_data()` for valid keys, expected negative key errors for oversize/duplicate/exhaustion cases, and successful BPF map updates keyed by pidfd.
