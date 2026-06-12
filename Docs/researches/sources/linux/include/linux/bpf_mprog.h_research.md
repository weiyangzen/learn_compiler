# Research: sources/linux/include/linux/bpf_mprog.h

## Purpose
This header defines the generic BPF multi-program attachment framework used by attach points that support ordered chains of programs, currently sched_cls/TCX-style users.

## Important APIs and Data Structures
- Iteration macros `bpf_mprog_foreach_tuple()` and `bpf_mprog_foreach_prog()` walk active program/link tuples or just programs.
- `BPF_MPROG_MAX` limits each chain to 64 array slots, with one slot reserved for NULL termination by `bpf_mprog_max()`.
- `struct bpf_mprog_fp` stores fast-path program pointers, while `struct bpf_mprog_cp` stores control-plane link pointers.
- `struct bpf_mprog_entry` is one active array view and points back to its bundle.
- `struct bpf_mprog_bundle` contains two entries for double-buffered updates, shared control-plane items, a deferred reference release pointer, revision counter, and count.
- `struct bpf_tuple` pairs a program and optional link.
- Inline helpers initialize bundles, find peer entries, increment/decrement count, test existence, mark/complete release, update revisions, copy/clear entries, grow/shrink arrays, and read/write tuple slots.
- Core APIs are `bpf_mprog_attach()`, `bpf_mprog_detach()`, and `bpf_mprog_query()`.
- `bpf_mprog_supported()` and `bpf_mprog_detach_empty()` gate supported program types and empty detach permission.

## Control Flow
An attach point holds its own external lock, fetches the active entry, and asks `bpf_mprog_attach()` or `bpf_mprog_detach()` to produce a new entry. The caller publishes the new entry at the attach point, waits for in-flight RCU readers if the entry changed, then commits the old entry to drop deferred references and bump the revision. Fast paths run under RCU and iterate over the active program array using READ_ONCE.

## Dependencies
The header includes BPF core and relies on BPF program/link refcounting, RCU publication by users, atomic64 revisions, and capability checks through `bpf_net_capable()`.

## Integration Points
The documented primary user is TC classifier multi-attach infrastructure. The framework integrates BPF links, BPF program arrays, UAPI attach flags such as before/after ordering, query operations, and attach-point-specific external locking such as RTNL.

## Risks
The framework requires callers to provide correct locking, RCU publication, and grace-period waits; the header does not enforce those. Off-by-one mistakes around NULL termination and `BPF_MPROG_MAX` would break iteration. Deferred reference release is different for link and non-link attachment, so callers must commit after readers drain. Revision checks must be honored to prevent stale updates.

## Test/Build Signals
Signals include TCX and sched_cls selftests for ordered attach, before/after directives, replacement, detach, query, revision mismatch, empty detach permission, concurrent readers during updates, and chain-size limit enforcement.
