# Research: sources/linux/kernel/bpf/offload.c

## Purpose
This file manages BPF program and map offload to network devices, including device-bound programs that are not fully offloaded. It registers offload-capable netdevices, tracks programs and maps per device, routes verifier and map operations to driver callbacks, and reports offload metadata to userspace.

## Important APIs/Data Structures
Key internal types are `struct bpf_offload_dev`, which wraps driver `bpf_prog_offload_ops`, private data, and registered netdevs; and `struct bpf_offload_netdev`, which links a netdev to its offload device plus lists of programs and maps. Important APIs include `bpf_prog_dev_bound_init()`, `bpf_prog_dev_bound_inherit()`, verifier hooks (`bpf_prog_offload_verifier_prep()`, `bpf_prog_offload_verify_insn()`, `bpf_prog_offload_finalize()`), instruction replacement/removal hooks, `bpf_prog_offload_compile()`, offloaded map ops, `bpf_offload_dev_*()` registration helpers, and device-bound metadata kfunc helpers.

## Control Flow
Program initialization validates program type, flags, and `prog_ifindex`, checks the device has `ndo_bpf`, then registers or finds a per-netdev offload record under `bpf_devs_lock`. Offloaded programs call driver prepare, instruction hook, finalize, translate, replace, and remove callbacks through the offdev ops. Netdev unregister removes the device from the rhashtable, either moves tracked objects to another netdev in the same offload device or destroys offloaded programs/maps. Offloaded map allocation validates privilege and map type, obtains the target netdev, calls `BPF_OFFLOAD_MAP_ALLOC`, and stores the map in the per-device list; lookup/update/delete/get-next-key call driver map ops under the offload lock.

## Dependencies
The file depends on netdevice operations, RTNL, `netdev_lock_ops`, rhashtable, BPF verifier infrastructure, XDP metadata ops, namespace path helpers, map/program ID reporting, and driver-provided `ndo_bpf`/offload callbacks.

## Integration Points
Verifier and JIT/offload code call the program hooks. BPF map core delegates offloaded map operations here. Network drivers register `bpf_offload_dev` objects and netdevices. Userspace `bpf_prog_info` and `bpf_map_info` are filled with ifindex, netns identifiers, and jited offload image bytes.

## Risks
Lock ordering is explicit: RTNL must not be taken while holding `bpf_devs_lock`, and some paths take RTNL first. Device unregister races with metadata kfunc resolution and info fill require careful locking and netns references. Object migration to alternate netdevs must preserve device equivalence. Offloaded programs must never execute on host; the installed fallback function warns if that happens.

## Test/Build Signals
Build signals include netdevice, rhashtable, XDP metadata, and BPF offload driver interfaces. Runtime tests should cover dev-bound flag validation, offload driver callback errors, netdev unregister with and without alternate devices, map offload operations, info fill after device removal, metadata kfunc checks, and program-map device matching.
