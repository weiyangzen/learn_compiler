# Research: sources/linux/kernel/bpf/memalloc.c

## Purpose
This file implements a BPF-specific memory allocator safe in contexts where normal `kmalloc()` may not be usable, including tracing and NMI-adjacent paths. It fronts kernel allocation with per-CPU bucket caches, asynchronously refills and trims them through `irq_work`, supports fixed-size and variable-size allocation modes, supports per-CPU objects, and provides RCU and RCU-tasks-trace delayed freeing.

## Important APIs/Data Structures
The central internal types are `struct bpf_mem_cache` and `struct bpf_mem_caches`. Public APIs include `bpf_mem_alloc_init()`, `bpf_mem_alloc_percpu_init()`, `bpf_mem_alloc_percpu_unit_init()`, `bpf_mem_alloc_destroy()`, `bpf_mem_alloc()`, `bpf_mem_free()`, `bpf_mem_free_rcu()`, `bpf_mem_cache_alloc()`, `bpf_mem_cache_free()`, `bpf_mem_cache_free_rcu()`, `bpf_mem_cache_raw_free()`, `bpf_mem_cache_alloc_flags()`, `bpf_mem_alloc_check_size()`, and `bpf_mem_alloc_set_dtor()`. Buckets cover sizes up to 4096 bytes with an `llist_node` header.

## Control Flow
Initialization allocates per-CPU cache objects, sets bucket sizing and watermarks, captures memcg context when enabled, and pre-fills a small number of objects. Allocation disables IRQs, uses a per-CPU `active` counter to serialize lockless list manipulation against refill work, pops a free object, stores its origin cache, and queues refill work when below the low watermark. Free pushes into the current CPU cache or an atomic extra list if the cache is active, then queues trim work above the high watermark. RCU freeing first waits for normal RCU, then waits for tasks-trace RCU before final destruction or reuse. Destroy marks caches draining, synchronizes irq work, drains all lists, waits for callbacks when needed, and frees per-CPU cache storage.

## Dependencies
The allocator depends on `llist`, per-CPU storage, `irq_work`, RCU, RCU tasks trace, memcg object accounting, `local_t`, and BPF allocator declarations from `<linux/bpf_mem_alloc.h>`.

## Integration Points
Hash maps, LPM trie, dynptr/kptr paths, and other BPF components use this allocator to allocate from BPF program or syscall contexts. Destructor hooks allow embedding subsystems to clean object payloads before freeing.

## Risks
This is concurrency-sensitive code. Incorrect `active` sequencing can corrupt per-CPU free lists under interrupt or NMI re-entry. RCU callback ordering protects sleepable programs; bypassing it can cause use-after-free. Watermark logic affects memory pressure and allocation latency. Pointer arithmetic assumes the hidden `llist_node` header is present for non-percpu allocations.

## Test/Build Signals
Build coverage requires memcg, RCU tasks trace, and BPF memory allocator declarations. Runtime signals include BPF map stress tests under tracing contexts, allocator failure handling, memcg accounting, destroy leak warnings, RCU delayed free tests, and per-CPU allocation size validation.
