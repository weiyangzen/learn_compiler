# Research: sources/linux/include/linux/uprobes.h

## Purpose
This header declares the user-space probe infrastructure used to plant breakpoints in user mappings, single-step original instructions, and handle return probes.

## Important APIs/Data Structures
Public consumer state is `struct uprobe_consumer` with handler, return handler, filter, list node, and ID. With `CONFIG_UPROBES`, internal task state includes `struct uprobe_task`, `struct hprobe`, `struct return_instance`, `struct return_consumer`, and `struct uprobes_state`. APIs cover registration, apply/unregister, mmap/munmap hooks, fork duplication, single-step notifiers, trampoline handling, and architecture-specific instruction operations.

## Control Flow
Registration associates an inode offset with a consumer. Mapping hooks install breakpoints, trap handlers run consumers, xol state single-steps original instructions, and return probes hijack/restore return addresses. Without `CONFIG_UPROBES`, functions become no-op or `-ENOSYS` stubs.

## Dependencies
It depends on errno, rbtree, wait queues, timers, seqlocks, mutexes, pages, VMAs, inodes, MM structs, and architecture uprobe definitions.

## Integration Points
Tracing, perf, BPF, and dynamic instrumentation use this header to attach to userspace instruction addresses.

## Risks
Instruction patching, lifetime races, SRCU/refcount transitions, and nested return-probe depth are delicate. Filters must confirm per-mm removal requests.

## Test/Build Signals
Signals include builds with and without `CONFIG_UPROBES`, uprobe/uretprobe selftests, mmap/fork/unmap tests, and architecture single-step exception tests.
