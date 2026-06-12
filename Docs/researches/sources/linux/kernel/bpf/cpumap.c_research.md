# Research: sources/linux/kernel/bpf/cpumap.c

## Purpose

`cpumap.c` implements `BPF_MAP_TYPE_CPUMAP`, an XDP redirect backend that queues XDP frames or generic skb redirects to per-destination-CPU kernel threads. The remote CPU can optionally run an XDP program, convert frames to skbs, and feed the normal networking stack through GRO.

## Important APIs/Data Structures

- `struct bpf_cpu_map`: BPF map wrapper containing an RCU array of `struct bpf_cpu_map_entry *`.
- `struct bpf_cpu_map_entry`: destination CPU state, including percpu bulk queues, ptr_ring, kthread, optional XDP program, GRO node, and deferred free work.
- `struct xdp_bulk_queue`: per-producer-CPU staging queue with local lock and flush-list node.
- Map ops: `cpu_map_alloc()`, `cpu_map_update_elem()`, `cpu_map_delete_elem()`, `cpu_map_lookup_elem()`, `cpu_map_get_next_key()`, `cpu_map_free()`, `cpu_map_redirect()`, `cpu_map_mem_usage()`.
- Redirect enqueue APIs: `cpu_map_enqueue()`, `cpu_map_generic_redirect()`, and `__cpu_map_flush()`.
- Worker path: `cpu_map_kthread_run()`, `cpu_map_bpf_prog_run_xdp()`, `cpu_map_bpf_prog_run_skb()`, and `cpu_map_gro_flush()`.

## Control Flow

Map allocation validates key/value sizes, flags, max entries, and allocates the destination pointer array. Updating an element copies `struct bpf_cpumap_val`, validates flags, qsize, and target CPU, then either deletes the entry for qsize zero or allocates a new entry. Entry allocation creates percpu bulk queues, a ptr_ring, optional compatible XDP program with expected attach type `BPF_XDP_CPUMAP`, a GRO node, and a CPU-bound kthread. Replacement uses RCU pointer exchange; old entries are freed through `queue_rcu_work()` after readers and flushers have quiesced.

XDP redirect enqueues frames into the current CPU's bulk queue under a local lock. Bulk queues are added to a per-context flush list and later flushed by `__cpu_map_flush()`, which produces frames into the destination ptr_ring and wakes the remote kthread. Generic skb redirect marks skb pointers with bit 0 and directly produces into the ptr_ring.

The remote kthread sleeps when the ring is empty and otherwise consumes batched entries. It separates marked skbs from XDP frames, runs the optional cpumap XDP program, handles PASS/DROP/REDIRECT/ABORTED actions, allocates skb cache entries for passed frames, builds skbs, emits tracepoints, sends skbs through GRO, and flushes GRO periodically or when the ring empties. Freeing stops the kthread only after RCU disconnection and drains/cleans the queue.

## Dependencies

The file depends on BPF map APIs, XDP frame/buff conversion and redirect APIs, ptr_ring, kthreads, workqueues, local locks, completions, GRO, tracepoints, netdevice, and BTF id registration. It also relies on `bpf_prog_map_compatible()` from core runtime compatibility logic.

## Integration Points

`cpu_map_ops` exposes the map type to the BPF map subsystem. `map_redirect` integrates with `bpf_redirect_map()`/XDP_REDIRECT through `__bpf_xdp_redirect_map()`. XDP driver paths enqueue frames with `cpu_map_enqueue()` and flush with `__cpu_map_flush()` via the BPF net context flush list. Generic redirect paths use `cpu_map_generic_redirect()`. Optional attached XDP programs run on the remote CPU and can redirect again.

## Risks

The lifetime model is delicate: producers run under RCU and softirq/NAPI constraints, old entries are freed only after RCU grace period, and kthreads must drain rings before memory is released. Pointer bit tagging distinguishes skb from XDP frame entries and must be cleared before use/free. Queue overflow drops frames, qsize is bounded but still user controlled, and remote XDP programs can redirect recursively through normal XDP redirect machinery. PREEMPT_RT safety depends on local locks around percpu bulk queues.

## Test/Build Signals

Tests should cover map creation validation, invalid CPU/qsize/value-size cases, update replacement and delete, optional program attach compatibility, XDP frame enqueue/flush/wakeup, generic skb redirect, ring overflow drops, remote XDP PASS/DROP/REDIRECT/ABORTED handling, GRO flushing, map free while traffic is in flight, tracepoint counters, and RCU-safe lookup under syscall and NAPI contexts.
