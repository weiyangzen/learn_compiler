# Research: sources/linux/include/linux/bpf_mem_alloc.h

## Purpose
This header declares BPF's specialized memory allocator abstraction for fast fixed-size and variable-size allocations, including per-CPU variants and RCU-delayed freeing.

## Important APIs and Data Structures
- `struct bpf_mem_alloc` holds per-CPU cache pointers, optional object cgroup, a percpu flag, deferred work, destructor context cleanup, and destructor context pointer.
- `bpf_mem_alloc_init()` initializes fixed-size or variable-size allocators depending on the `size` argument.
- `bpf_mem_alloc_percpu_init()` and `bpf_mem_alloc_percpu_unit_init()` initialize non-fixed and unit-sized per-CPU allocators.
- `bpf_mem_alloc_destroy()` tears down allocator state.
- `bpf_mem_alloc_set_dtor()` installs object destructor and destructor-context cleanup callbacks.
- `bpf_mem_alloc_check_size()` validates kmalloc-equivalent allocation sizes.
- Variable-size APIs are `bpf_mem_alloc()`, `bpf_mem_free()`, and `bpf_mem_free_rcu()`.
- Fixed-cache APIs are `bpf_mem_cache_alloc()`, `bpf_mem_cache_free()`, `bpf_mem_cache_free_rcu()`, `bpf_mem_cache_raw_free()`, and `bpf_mem_cache_alloc_flags()`.

## Control Flow
Users initialize an allocator for a known object size or a family of sizes. Allocation paths draw from BPF memory caches, while free paths either release immediately or defer through RCU-safe mechanisms when objects may still be visible to BPF programs. Destroy waits for or schedules cleanup of per-CPU caches and destructor contexts.

## Dependencies
The header depends on compiler annotations and workqueues, and references `struct obj_cgroup` for memory charging. Implementations integrate with BPF map storage and local storage code.

## Integration Points
The allocator is used by BPF maps and local storage to reduce allocation overhead and support BPF-safe delayed freeing. It integrates with memory cgroups, per-CPU allocation, RCU lifetimes, and map/object destructors.

## Risks
Using a fixed-size allocator with the wrong object size can corrupt memory. Per-CPU variable-size allocation is intentionally constrained to avoid excessive memory consumption. RCU-free APIs must be used for objects reachable by concurrent BPF execution. Destructor callbacks must not outlive their context.

## Test/Build Signals
Signals include allocator initialization/destroy tests, fixed and variable allocation/free stress, RCU-delayed free tests, per-CPU allocation tests, memcg accounting checks, destructor invocation tests, and BPF map/local-storage selftests under concurrency.
