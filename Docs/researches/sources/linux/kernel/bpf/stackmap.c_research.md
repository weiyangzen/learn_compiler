# Research: sources/linux/kernel/bpf/stackmap.c

## Purpose
This file implements BPF stack trace maps and stack helper functions. It allocates stack map storage, captures kernel or user callchains, optionally translates user instruction pointers into build ID plus file offset records, and exposes stack IDs or raw stack data to BPF programs and syscalls.

## Important APIs and Data Structures
`struct stack_map_bucket` stores a freelist node, hash, entry count, and variable stack data. `struct bpf_stack_map` embeds `struct bpf_map`, preallocated element memory, a per-CPU freelist, bucket count, and bucket pointer array. Key helpers include `stack_map_alloc()`, `__bpf_get_stackid()`, `__bpf_get_stack()`, `bpf_stackmap_extract()`, and `stack_trace_map_ops`. Public BPF helper prototypes are provided for `bpf_get_stackid`, perf-event stack ID lookup, `bpf_get_stack`, sleepable stack reads, task stack reads, and perf-event stack reads.

## Control Flow
Allocation validates map flags, key/value sizes, max depth, and power-of-two bucket sizing, then reserves perf callchain buffers and preallocates buckets into a per-CPU freelist. Stack ID helpers collect or reuse perf callchains, apply skip depth, hash stack IPs, optionally build ID records, compare against the existing bucket, and either return an existing ID, reject collisions without `BPF_F_REUSE_STACKID`, or install a new bucket with `xchg()`. Raw stack helpers validate flags and buffer alignment, collect current or task callchains, copy IPs or build ID records, zero unused output bytes, and clear the whole output on validation or capture errors. Map extraction atomically removes a bucket, copies its data, optionally reinserts it, and recycles replaced buckets.

## Dependencies
The implementation depends on BPF map infrastructure, perf callchain collection, stacktrace support, build ID parsing, VMA lookup under mmap read locking, RCU for faulting callchain paths, per-CPU freelists, jhash, BTF IDs, and syscall/user-copy APIs. It also uses `mmap_unlock_work` to safely release `current->mm` after build ID walking in contexts that cannot directly unlock.

## Integration Points
`stack_trace_map_ops` registers this as the backing implementation for BPF stack trace maps. BPF helper prototypes are consumed by verifier/helper dispatch code for tracing, perf-event, sleepable, and task-stack contexts. Perf-event variants split mixed callchains at `PERF_CONTEXT_USER` so kernel and user requests see the right segment. Syscall map operations can iterate keys, delete entries, and lookup-and-delete through `bpf_stackmap_extract()`.

## Risks
Build ID conversion depends on valid user VMAs and may fall back to raw IP status per entry; no-fault and sleepable paths have different locking constraints. Hash collisions are expected and require `BPF_F_REUSE_STACKID` to replace existing buckets. `bpf_stackmap_extract()` uses `xchg()` even for non-delete lookups, so concurrent updates can replace or recycle buckets around extraction. Value-size and skip-depth arithmetic must remain aligned with `sysctl_perf_event_max_stack` to avoid truncation or out-of-bounds copies. Crosstask user stack walking is explicitly unsupported.

## Test and Build Signals
Build signals include `CONFIG_STACKTRACE`, perf event callchain APIs, BTF map IDs, and build ID helpers. Runtime tests should cover invalid create flags and sizes, stack ID reuse versus `-EEXIST`, `BPF_F_FAST_STACK_CMP`, user build ID fallback statuses, perf-event callchain splitting, sleepable versus non-sleepable helpers, task stack access, key iteration, lookup-and-delete, deletion, memory usage reporting, and output zeroing on errors.
