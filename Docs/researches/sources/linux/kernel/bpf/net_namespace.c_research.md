# Research: sources/linux/kernel/bpf/net_namespace.c

## Purpose
This file manages BPF programs and BPF links attached to network namespaces. It supports direct program attachment for selected netns attach points, multi-link attachment for link-based APIs, query/detach/update operations, and automatic link detachment when a net namespace exits.

## Important APIs/Data Structures
The central structure is `struct bpf_netns_link`, embedding `struct bpf_link` plus a non-refcounted `struct net *`, list node, and `enum netns_bpf_attach_type`. Public APIs include `netns_bpf_prog_query()`, `netns_bpf_prog_attach()`, `netns_bpf_prog_detach()`, and `netns_bpf_link_create()`. `netns_bpf_mutex` protects the netns BPF state.

## Control Flow
Direct attach validates flags and attach type, rejects concurrent link attachments, runs type-specific checks, builds or updates a one-entry run array, stores the attached program, and drops the old program. Link creation obtains the target netns from fd, allocates and primes a BPF link, validates capacity and type-specific rules, appends the link to the per-net list, rebuilds the run array, and enables attach-point static branches when needed. Link release removes the link, rebuilds or clears the run array, disables attach-point usage, and NULLs the net pointer. Pernet pre-exit clears all run arrays, NULLs every link's net pointer, disables usage, and drops direct programs.

## Dependencies
The file depends on net namespace APIs, BPF link core, BPF program arrays, flow dissector checks, optional inet socket lookup static keys, RCU pointer replacement, and userspace copy helpers.

## Integration Points
Netns attach types are translated from user `bpf_attach_type` values. Flow dissector and socket lookup paths consume the per-net `run_array`. Link fdinfo and link info expose netns inode and attach type. Pernet operations integrate with namespace lifecycle.

## Risks
The link does not hold a netns reference by design, so all access to `net_link->net` must stay under `netns_bpf_mutex` and respect pre-exit NULLing. Direct program attachment and link attachment are intentionally incompatible. Failure to rebuild run arrays correctly on release can leave stale programs. Static branch accounting for socket lookup must match link attach/release and netns teardown.

## Test/Build Signals
Build signals depend on `CONFIG_INET` for socket lookup static branch handling. Runtime tests should cover direct flow dissector attach/detach, link attach/update/detach for flow dissector and socket lookup, query output, netns teardown auto-detach, direct-vs-link exclusion, and max-link limit enforcement.
