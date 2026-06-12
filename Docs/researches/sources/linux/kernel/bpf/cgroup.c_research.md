# Research: sources/linux/kernel/bpf/cgroup.c

## Purpose

`cgroup.c` implements cgroup-attached BPF program lifecycle, inheritance, query, link support, runtime execution hooks, cgroup-local storage helpers, and verifier operations for cgroup device, sysctl, and socket-option program types. It is the bridge between cgroup hierarchy state and BPF program arrays run from networking, device, sysctl, sockopt, and LSM-cgroup hooks.

## Important APIs/Data Structures

- `cgroup_bpf_enabled_key[MAX_CGROUP_BPF_ATTACH_TYPE]`: static-key array gating cgroup BPF hook fast paths.
- `bpf_prog_run_array_cg()`: runs the effective program array for one attach type under RCU and installs `bpf_cg_run_ctx`.
- Lifecycle: `cgroup_bpf_lifetime_notifier_init()`, `cgroup_bpf_inherit()`, `cgroup_bpf_offline()`, `cgroup_bpf_release_fn()`, `cgroup_bpf_release()`.
- Attachment APIs: `cgroup_bpf_prog_attach()`, `cgroup_bpf_prog_detach()`, `cgroup_bpf_link_attach()`, `cgroup_bpf_prog_query()`.
- Internal attach state: `struct bpf_prog_list`, `struct bpf_cgroup_link`, `cgrp->bpf.progs[]`, `cgrp->bpf.effective[]`, `cgrp->bpf.flags[]`, `cgrp->bpf.revisions[]`, and storage arrays.
- Runtime hook APIs: `__cgroup_bpf_run_filter_skb()`, `__cgroup_bpf_run_filter_sk()`, `__cgroup_bpf_run_filter_sock_addr()`, `__cgroup_bpf_run_filter_sock_ops()`, `__cgroup_bpf_check_dev_permission()`, `__cgroup_bpf_run_filter_sysctl()`, and sockopt variants under `CONFIG_NET`.
- Helper prototypes: `bpf_get_local_storage_proto`, `bpf_get_retval_proto`, `bpf_set_retval_proto`, sysctl helper protos, sockopt helper protos, and `cgroup_common_func_proto()`.

## Control Flow

Cgroup online notification calls `cgroup_bpf_inherit()`, which initializes per-cgroup BPF state, holds parent references, initializes program lists, and computes inherited effective arrays for every attach type. Offline kills the cgroup BPF percpu ref; final release is deferred to the dedicated `cgroup_bpf_destroy` workqueue, where attached programs, links, trampolines, arrays, storages, and parent references are released.

Attachment flows through `cgroup_bpf_prog_attach()` or `cgroup_bpf_link_attach()` into `__cgroup_bpf_attach()` under `cgroup_mutex`. The function validates flag combinations, finds the cgroup attach type, checks optimistic revision, enforces hierarchy override/multi rules, allocates cgroup storage, inserts or replaces a `bpf_prog_list` entry, links LSM cgroup trampolines if needed, recomputes effective program arrays for all descendants, updates revision/static keys, and links new storage. Detach marks the entry empty, recomputes effective arrays, falls back to in-place purge on allocation failure, then removes the list node and drops references.

Effective arrays are built by walking from the target cgroup up through parents. Multi-attach parents can contribute multiple programs, override rules suppress ancestors as needed, and `BPF_F_PREORDER` controls ordering within the combined array. Runtime hooks fetch the relevant cgroup from a socket, task, or context, prepare hook-specific context objects, and call `bpf_prog_run_array_cg()`. Sockopt and sysctl paths additionally copy or allocate user-visible buffers so BPF programs can inspect or override values.

## Dependencies

The file depends on cgroup core (`<linux/cgroup.h>` and `../cgroup/cgroup-internal.h>`), BPF verifier/runtime/link APIs, LSM cgroup trampoline APIs, networking socket/skbuff APIs, sysctl APIs, and optional `CONFIG_NET`, `CONFIG_INET`, and `CONFIG_BPF_LSM` facilities. It also depends on common program-array logic from `core.c` (`bpf_prog_array_alloc/free/length/delete_safe_at/copy_to_user`) and cgroup storage map helpers.

## Integration Points

Externally visible attach/detach/query functions are called from the BPF syscall layer. Hook runners are exported or used by networking, socket, sysctl, device, and LSM paths. Verifier ops `cg_dev_verifier_ops`, `cg_sysctl_verifier_ops`, and `cg_sockopt_verifier_ops` define context access and helpers for specific cgroup program types. Link operations integrate with generic `struct bpf_link` lifecycle, including detach, replacement, fdinfo, and link-info reporting.

## Risks

This file has high concurrency and lifetime risk: effective arrays are RCU-protected, program/link lists require `cgroup_mutex`, cgroup destruction is asynchronous, and link release can race cgroup auto-detach. Attach flag combinations and revision checks are subtle, especially relative insertion, replacement, multi/preorder ordering, and LSM attach-type slot reuse. Sockopt/sysctl paths manipulate user buffers and lengths; incorrect bounds or ownership handling can cause leaks, wrong bypass behavior, or invalid copies. Fallback purge after effective-array allocation failure intentionally mutates arrays in place and needs careful ordering with dummy programs.

## Test/Build Signals

Build signals include coverage for `CONFIG_CGROUP_BPF`, `CONFIG_BPF_LSM`, `CONFIG_NET`, and `CONFIG_INET` combinations. Runtime tests should exercise attach/detach/query revisions, link attach/update/detach, hierarchy inheritance with override and multi flags, relative before/after insertion, cgroup deletion auto-detach, LSM cgroup shims, storage helpers, skb ingress/egress return translation, sysctl value override, setsockopt bypass and buffer export, getsockopt retval propagation, and verifier context access rules for device/sysctl/sockopt programs.
