# Research: sources/linux/include/linux/bpf-cgroup-defs.h

## Purpose
This header holds the core cgroup-BPF data definitions that must be visible to cgroup structures without pulling in the heavier execution API. It defines cgroup attach-type slots and the per-cgroup storage for attached and effective BPF programs.

## Important APIs and Data Structures
- `CGROUP_LSM_NUM` is ten when BPF LSM is enabled and zero otherwise, reserving cgroup attach slots for LSM hooks.
- `enum cgroup_bpf_attach_type` enumerates cgroup-BPF attachment sites: ingress/egress, socket create/release, sockops, device, bind/connect/sendmsg/recvmsg/getpeername/getsockname, sysctl, getsockopt/setsockopt, and optional LSM range.
- `struct cgroup_bpf` contains RCU-protected effective program arrays per attach type, per-type hlist heads of directly attached programs, flags, revision counters, shared storage list, inactive replacement array, a percpu refcount, and deferred release work.
- When `CONFIG_CGROUP_BPF` is disabled, `struct cgroup_bpf` is an empty placeholder.

## Control Flow
Attach and detach operations update the per-type `progs` lists, build replacement effective arrays into `inactive`, publish them through the RCU `effective[]` slots, and bump revisions. Cgroup removal uses `refcnt` and `release_work` to defer cleanup until references and attached programs are handled.

## Dependencies
The active definition depends on `linux/list.h`, `linux/percpu-refcount.h`, and `linux/workqueue.h`, plus `struct bpf_prog_array` from BPF core. Optional LSM slots depend on `CONFIG_BPF_LSM`.

## Integration Points
This definition is embedded in cgroup state and consumed by `bpf-cgroup.h` execution wrappers, BPF link attach/detach code, cgroup storage maps, and optional cgroup-LSM shims.

## Risks
The attach-type enum order is an ABI-like internal indexing contract for arrays, static keys, revisions, and storage. Optional LSM range arithmetic must remain valid when `CGROUP_LSM_NUM` is zero. RCU publication and percpu refcount teardown must remain synchronized with cgroup destruction.

## Test/Build Signals
Build coverage should include `CONFIG_CGROUP_BPF` on/off and `CONFIG_BPF_LSM` on/off. Runtime signals include cgroup attach/detach/query tests, multi-attach flag behavior, cgroup removal with active programs, storage cleanup, and revision changes after updates.
