# Research: sources/linux/include/net/tcx.h

## Purpose
This header defines TCX, the BPF multi-program attachment infrastructure for traffic-control ingress and egress hooks. It bridges `net_device` TCX entries, mini qdisc compatibility, BPF links, and feature-gated attach/query/uninstall entry points.

## Important APIs/Data Structures
- `struct tcx_entry` stores the RCU mini qdisc pointer, `bpf_mprog_bundle`, active miniq count, and RCU free head.
- `struct tcx_link` embeds `struct bpf_link` and records the target `net_device`.
- `tcx_entry_fetch()`, `tcx_entry_update()`, `tcx_entry_fetch_or_create()`, and `tcx_entry_free()` manage per-device ingress/egress entries.
- `tcx_prog_attach()`, `tcx_link_attach()`, `tcx_prog_detach()`, `tcx_prog_query()`, and `dev_tcx_uninstall()` form the syscall-facing API when enabled.

## Control Flow
Under RTNL, callers fetch or allocate a `bpf_mprog_entry`, attach or detach BPF programs, and publish the active entry to `dev->tcx_ingress` or `dev->tcx_egress` with RCU assignment. `tcx_entry_sync()` waits for old entry users after the bundle swaps active sides. Packet execution records ingress state on the skb and maps TCX action codes to pass, drop, redirect, or continue semantics.

## Dependencies
The file depends on `CONFIG_NET_XGRESS`, `CONFIG_BPF_SYSCALL`, BPF link and multi-program APIs, `net/sch_generic.h`, RTNL locking assertions, RCU, qdisc skb control blocks, and ingress/egress queue accounting helpers.

## Integration Points
TCX attaches BPF programs to `net_device` ingress and egress paths while coexisting with classic traffic-control mini qdiscs. BPF syscall handlers use the attach/query functions, and device teardown calls `dev_tcx_uninstall()`.

## Risks
All entry updates require RTNL and correct RCU lifetime handling. Active state is a combination of BPF program count and mini qdisc count, so forgetting either path can leak entries or remove a live hook. Disabled configurations return `-EINVAL`, which callers must treat as unsupported rather than transient failure.

## Test/Build Signals
Build should cover enabled and disabled `CONFIG_NET_XGRESS`/`CONFIG_BPF_SYSCALL` combinations. Runtime tests should attach multiple programs, swap bundles, query order, uninstall on device teardown, verify ingress marking, and validate action-code conversion.
