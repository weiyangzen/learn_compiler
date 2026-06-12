# Research: sources/linux/kernel/bpf/queue_stack_maps.c

## Purpose
This file implements BPF queue and stack map types. Both use the same circular buffer storage and differ only in pop/peek direction: queue reads from tail FIFO-style, while stack reads from the element before head LIFO-style.

## Important APIs/Data Structures
`struct bpf_queue_stack` embeds `struct bpf_map`, an `rqspinlock_t`, `head`, `tail`, `size`, and an aligned flexible `elements[]` array. Published map ops are `queue_map_ops` and `stack_map_ops`. Important helpers include `queue_stack_map_alloc_check()`, `queue_stack_map_alloc()`, `queue_stack_map_push_elem()`, `queue_map_pop_elem()`, `stack_map_pop_elem()`, and peek variants.

## Control Flow
Allocation validates zero key size, nonzero value size, allowed flags, map access flags, and a value size userspace can access, then allocates `max_entries + 1` slots to distinguish full from empty. Push validates flags, locks with IRQ save, optionally overwrites the oldest element when full and `BPF_EXIST` is set, copies the value to `head`, and advances `head` with wraparound. Queue get reads from `tail` and optionally advances it. Stack get reads from `head - 1` and optionally moves `head` backward. Lookup/update/delete/get-next-key are unsupported because these map types use push/pop/peek APIs.

## Dependencies
The file depends on BPF map core, BTF IDs, map memory helpers, raw resched-aware spinlocks, and access flag validation. It includes `percpu_freelist.h` but does not use it in this implementation.

## Integration Points
The BPF syscall and helper layers invoke the map ops for `BPF_MAP_TYPE_QUEUE` and `BPF_MAP_TYPE_STACK`. Map-in-map compatibility uses `bpf_map_meta_equal()`. BTF IDs expose `struct bpf_queue_stack` for map introspection.

## Risks
The circular buffer must maintain one spare slot or full/empty detection breaks. `BPF_EXIST` has special overwrite semantics rather than normal map-update semantics. Lock acquisition can fail with `-EBUSY`. Unsupported generic map operations return `NULL`, `-EINVAL`, or `-ENOTSUPP`-style errors through map ops, so callers must use the right helper family.

## Test/Build Signals
Build signals include BTF ID generation and BPF map ops registration. Runtime tests should cover FIFO and LIFO behavior, empty zero-fill plus `-ENOENT`, full map `-E2BIG`, overwrite with `BPF_EXIST`, invalid flags, wraparound, and memory usage accounting.
