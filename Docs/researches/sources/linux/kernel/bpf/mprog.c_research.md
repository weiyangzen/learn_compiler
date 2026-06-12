# Research: sources/linux/kernel/bpf/mprog.c

## Purpose
This file implements common ordered multi-program attach-list operations for BPF attach points that support more than one program. It resolves relative program or link references, inserts, replaces, deletes, and queries entries while enforcing revision and positioning constraints.

## Important APIs/Data Structures
The primary public functions are `bpf_mprog_attach()`, `bpf_mprog_detach()`, and `bpf_mprog_query()`. Internal helpers operate on `struct bpf_mprog_entry`, `struct bpf_mprog_fp`, `struct bpf_mprog_cp`, and `struct bpf_tuple`, where a tuple pairs a `struct bpf_prog *` with an optional `struct bpf_link *`.

## Control Flow
Attach first checks optional revision freshness, rejects duplicate new programs, resolves a relative tuple from an ID or fd, and determines a target index from replace, before, and after rules. If replacing, it overwrites the exact old slot; otherwise it copies to the peer entry, grows the array, inserts at the computed index, and increments the entry count. Detach similarly resolves rules, fetches the target program/link at the selected position, rejects deleting link-owned entries through the program-only path, copies to the peer entry, shrinks it, decrements count, and marks removed objects for release. Query copies revision, count, program IDs, program flags, link IDs, and link flags to userspace.

## Dependencies
The implementation depends on core BPF program and link reference APIs, `linux/bpf_mprog.h` helpers for peer entries and array manipulation, userspace copy helpers, and attach flag definitions such as `BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_REPLACE`, `BPF_F_LINK`, and `BPF_F_ID`.

## Integration Points
Attach-point implementations call these helpers to share consistent ordered-list semantics. BPF links are integrated by storing the link in control-plane entries while fast-path entries expose the program pointer.

## Risks
Index semantics are subtle: `-1` and `total` are accepted as front/back sentinels in delete and relative attach rules. All independently specified rules must agree on the same position or the operation fails. Link-owned programs must not be removed through paths that cannot also release the link. Revision checks protect against stale userspace updates but only when callers pass a nonzero revision.

## Test/Build Signals
Build signals come from `linux/bpf_mprog.h` and BPF link APIs. Runtime tests should cover insert before/after first and last entries, replacement, duplicate rejection, link-vs-program deletion, stale revision `-ESTALE`, full list `-ERANGE`, query truncation `-ENOSPC`, and fd/id relative resolution.
