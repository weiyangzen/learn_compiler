# Research: sources/linux/kernel/events/callchain.c

## Purpose
`callchain.c` implements perf event callchain buffer allocation, retrieval, stack collection orchestration, uretprobe trampoline fixups, and sysctl controls for maximum callchain depth and context markers.

## Important APIs/Data Structures
- `struct callchain_cpus_entries` owns an RCU head and per-CPU arrays of `struct perf_callchain_entry`.
- `sysctl_perf_event_max_stack` and `sysctl_perf_event_max_contexts_per_stack` control callchain sizing.
- `callchain_recursion` is a per-CPU recursion guard indexed by perf contexts.
- `nr_callchain_events`, `callchain_mutex`, and `callchain_cpus_entries` manage buffer lifetime.
- Weak hooks `perf_callchain_kernel()` and `perf_callchain_user()` are architecture-supplied stack walkers.
- Public APIs include `get_callchain_buffers()`, `put_callchain_buffers()`, `get_callchain_entry()`, `put_callchain_entry()`, and `get_perf_callchain()`.
- `callchain_sysctl_table` registers `/proc/sys/kernel/perf_event_max_stack` and `/proc/sys/kernel/perf_event_max_contexts_per_stack`.

## Control Flow
When the first callchain-using event is created, `get_callchain_buffers()` validates the requested max stack and allocates one callchain storage block per possible CPU, sized for all perf contexts. Later users increment a reference count. `get_callchain_entry()` obtains a recursion context, RCU-dereferences the per-CPU buffer set, and returns the current CPU's entry slice. `get_perf_callchain()` initializes a context, optionally records kernel and user context markers, invokes architecture stack walkers, handles deferred user callchains, fixes uretprobe trampoline entries, releases the recursion context, and returns the populated entry. When the last event is released, buffers are removed through RCU. Sysctl writes are rejected with `-EBUSY` while callchain events are active.

## Dependencies
- Perf event core types and helpers from `linux/perf_event.h` and `"internal.h"`.
- Slab allocation, RCU, mutexes, atomics, per-CPU data, scheduler task stack helpers, and sysctl infrastructure.
- Architecture stack walking via weak `perf_callchain_kernel()` and `perf_callchain_user()` overrides.
- Optional uprobes support for return trampoline replacement.

## Integration Points
- Perf sampling calls `get_perf_callchain()` to attach call stacks to events.
- Uprobe return probes integrate through `fixup_uretprobe_trampoline_entries()` when `CONFIG_UPROBES` is enabled.
- Sysctl registration happens at `core_initcall`, exposing tuning under `kernel`.
- Buffer lifetime is tied to perf event creation and destruction through reference counting.

## Risks
- Buffers are accessed from NMI context, so allocation uses manual per-CPU storage rather than normal percpu allocation.
- Recursion handling must be correct to avoid corrupting per-CPU callchain buffers.
- Sysctl size changes while events are active would invalidate buffer sizing, so writes are blocked with active users.
- Cross-task user callchains are rejected unless kernel collection is also requested.
- Uretprobe fixup assumes trampoline entries line up with pending return instances.

## Test/Build Signals
- `callchain.o` is unconditionally included by `kernel/events/Makefile`.
- Build coverage should include architectures that override kernel/user callchain walkers and configurations with and without `CONFIG_UPROBES`.
- Runtime tests should create perf events with callchains, exceed `perf_event_max_stack` to observe `-EOVERFLOW`, modify sysctls when idle, verify `-EBUSY` while active, and sample user stacks with uretprobes.
