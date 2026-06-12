# Research: sources/linux/kernel/bpf/tcx.c

## Purpose

`tcx.c` implements BPF program and BPF link attachment for TCX ingress and egress hooks on network devices. It wraps the generic multi-program (`bpf_mprog`) attach/detach/query machinery with netdevice lookup, RTNL locking, and TCX-specific link metadata.

## Important APIs/Data Structures

- Public attach/query functions: `tcx_prog_attach()`, `tcx_prog_detach()`, `tcx_prog_query()`, and `tcx_uninstall()`.
- Link API: `tcx_link_attach()` creates a persistent `BPF_LINK_TYPE_TCX` link; `tcx_link_lops` supplies release, detach, dealloc, update, fdinfo, and fill-info callbacks.
- `struct tcx_link` stores the generic `struct bpf_link` plus the attached `struct net_device *`.
- TCX entry helpers from `net/tcx.h` are used: `tcx_entry_fetch_or_create()`, `tcx_entry_fetch()`, `tcx_entry_update()`, `tcx_entry_sync()`, `tcx_entry_free()`, `tcx_entry_is_active()`, and `tcx_skeys_inc()/dec()`.
- Generic multi-program helpers include `bpf_mprog_attach()`, `bpf_mprog_detach()`, `bpf_mprog_commit()`, `bpf_mprog_query()`, and `bpf_mprog_clear_all()`.

## Control Flow

Classic program attach takes RTNL, looks up the target netdevice by `target_ifindex` in the caller's net namespace, optionally gets a replacement program for `BPF_F_REPLACE`, creates or fetches the TCX entry for ingress or egress, and calls `bpf_mprog_attach()`. If the attach installs a new entry object, the device entry is updated, TCX state is synchronized, and static keys are incremented. Failures free newly created empty entries and drop replacement references.

Classic detach also runs under RTNL. It fetches the device entry, asks `bpf_mprog_detach()` to remove a program or relative position, updates the device to either the new active entry or `NULL`, synchronizes TCX state, decrements static keys, commits the entry, and frees it when it becomes empty.

`tcx_link_attach()` allocates a `struct tcx_link`, primes a BPF link fd/id, attaches the link into the TCX multi-program entry, and settles the link only after the attach succeeds. Link release performs the detach path and nulls `tcx->dev`. Link update replaces the linked program in-place using `BPF_F_REPLACE | BPF_F_ID` and swaps `link->prog` on success. `tcx_uninstall()` handles netdevice teardown by clearing active entries and detaching all program/link tuples.

## Dependencies

This file depends on networking namespace state, RTNL serialization, netdevice lifetime rules, TCX entry storage, and the generic BPF multi-program framework. It also depends on BPF link lifetime primitives from `syscall.c`, including `bpf_link_init()`, `bpf_link_prime()`, `bpf_link_settle()`, and `bpf_link_cleanup()`.

## Integration Points

`syscall.c` dispatches `BPF_PROG_ATTACH`, `BPF_PROG_DETACH`, `BPF_PROG_QUERY`, and `BPF_LINK_CREATE` for `BPF_TCX_INGRESS` and `BPF_TCX_EGRESS` to this file. Netdevice teardown integrates through `tcx_uninstall()`, which marks attached links as disconnected by setting their device pointer to `NULL`. User-visible link metadata is exposed through fdinfo and `BPF_OBJ_GET_INFO_BY_FD`.

## Risks

The main risks are lifetime and synchronization bugs around netdevice removal, link release, and multi-program revision handling. All device entry mutations rely on RTNL; callers that bypass that expectation would race. Static key increments/decrements must match active entry transitions, or TCX fast paths can remain enabled or disabled incorrectly. Link update must drop the right program references when `nprog == oprog` or replacement fails.

## Test/Build Signals

Relevant tests should attach, replace, order, query, detach, and link-update TCX programs on ingress and egress. Device removal should leave link fdinfo reporting ifindex zero and detach paths should not warn. Revision and relative-fd failure tests are important because this file forwards those fields into `bpf_mprog_attach()` and `bpf_mprog_detach()`. Builds require networking and TCX support paths that define `net/tcx.h` helpers.
