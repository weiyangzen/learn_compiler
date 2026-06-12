# Research: sources/linux/include/linux/bpf-cgroup.h

## Purpose
This header exposes the cgroup-BPF execution, attach, detach, query, storage, and helper-prototype interfaces. It turns cgroup attach-type slots into fast guarded call sites for networking, device, sysctl, and socket-option paths.

## Important APIs and Data Structures
- `to_cgroup_bpf_attach_type()` maps UAPI `enum bpf_attach_type` values to internal `enum cgroup_bpf_attach_type` slots.
- `cgroup_bpf_enabled_key[]` and `cgroup_bpf_enabled()` provide static-branch gating per attach type.
- `struct bpf_storage_buffer`, `struct bpf_cgroup_storage`, and `cgroup_storage_type()` define shared and percpu cgroup local storage backing.
- `struct bpf_cgroup_link` embeds `struct bpf_link` with a target cgroup.
- `struct bpf_prog_list` stores directly attached program or link, cgroup storage per storage type, and attach flags.
- Internal execution APIs include filters for skb, socket, socket address, sock_ops, device permission, sysctl, setsockopt, getsockopt, and kernel getsockopt.
- Public macros such as `BPF_CGROUP_RUN_PROG_INET_INGRESS`, `BPF_CGROUP_RUN_PROG_INET_BIND_LOCK`, and `BPF_CGROUP_RUN_PROG_GETSOCKOPT` guard and dispatch to internal runners.
- Attach/query APIs are `cgroup_bpf_prog_attach()`, `cgroup_bpf_prog_detach()`, `cgroup_bpf_link_attach()`, and `cgroup_bpf_prog_query()`.

## Control Flow
Networking and cgroup-sensitive call sites invoke the `BPF_CGROUP_RUN_*` macros. Each macro checks the static key and sometimes whether a socket's cgroup has a non-empty effective program array, then calls the matching `__cgroup_bpf_run_filter_*()` function. Address-changing socket hooks lock the socket where required. Attach/detach code updates cgroup program lists and effective arrays; storage assignment binds map-backed storage to the program and cgroup.

## Dependencies
The header depends on BPF core, cgroup-BPF definitions, jump labels, per-CPU support, rbtrees, socket types, and UAPI BPF attributes. Many paths are compiled only under `CONFIG_CGROUP_BPF`; otherwise attach APIs return errors and execution macros become no-ops or pass-throughs.

## Integration Points
Integration spans socket lifecycle, packet ingress/egress, bind/connect/sendmsg/recvmsg, sock_ops, device-cgroup permission checks, sysctl, socket options, BPF links, cgroup local storage maps, and common BPF helper prototypes. It also declares cgroup LSM run shims used when BPF LSM and cgroup BPF interact.

## Risks
Macro call sites often evaluate socket state and must avoid NULL or non-fullsock misuse. Locking variants must match the socket operation context. Return values can carry both errors and policy flags, as in bind capability bypass. Disabled-configuration stubs return `-EINVAL` or no-op values, so callers must not depend on side effects when cgroup BPF is absent. Static-key and effective-array state must stay synchronized to avoid missed enforcement or unnecessary overhead.

## Test/Build Signals
Signals include cgroup BPF selftests for attach, detach, query, multi/override flags, storage maps, socket address rewriting, device policy, sysctl policy, getsockopt/setsockopt, and disabled `CONFIG_CGROUP_BPF` builds. Runtime networking tests should cover both locked and unlocked wrappers.
