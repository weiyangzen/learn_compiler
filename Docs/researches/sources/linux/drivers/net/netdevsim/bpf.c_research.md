# Research: sources/linux/drivers/net/netdevsim/bpf.c

## Purpose
Netdevsim BPF offload simulator. It provides controllable verifier, TC, XDP, and offloaded-map behavior for kernel selftests without real hardware offload.

## Important APIs/Data Structures
`struct nsim_bpf_bound_prog` tracks an offloaded program, debugfs directory, state string, and loaded flag. `struct nsim_bpf_bound_map` implements a tiny simulated offloaded map with two key/value slots. Key entry points are `nsim_bpf_setup_tc_block_cb()`, `nsim_bpf_disable_tc()`, `nsim_bpf()`, `nsim_bpf_dev_init()`, `nsim_bpf_dev_exit()`, `nsim_bpf_init()`, and `nsim_bpf_uninit()`. It registers `bpf_prog_offload_ops` and `bpf_map_dev_ops`.

## Control Flow
BPF offload device initialization creates debugfs state and registers verifier callbacks. Verifier prepare can reject binding, creates per-program state, verifier instruction hook can delay and eventually accept or reject, translation marks state `xlated`, and destroy removes debugfs/list state. TC offload accepts only classifier-BPF setup on chain 0 with `ETH_P_ALL`, then installs or removes the tracked offloaded program. XDP setup supports driver and hardware-offload modes, with debugfs gates and mutual exclusion between TC and XDP hardware offload. Offloaded map allocation accepts only array/hash maps with at most two entries and no flags, then implements lookup/update/delete/next-key in memory.

## Dependencies
The file depends on BPF verifier/offload internals, TC cls_bpf offload structures, XDP attachment helpers, RTNL assertions, debugfs, mutex/list management, and netdevsim core structures from `netdevsim.h`.

## Integration Points
`dev.c` initializes the per-device BPF offload device, and netdev instances call `nsim_bpf_init()` to register their netdevice with that offload device. Netdevice BPF commands enter through `nsim_bpf()`. TC integration uses `nsim_bpf_setup_tc_block_cb()` as the block callback.

## Risks
The simulator intentionally has tiny resource limits and debugfs-controlled failure modes, so behavior is not a hardware capacity model. Offload state consistency is guarded with warnings but can be invalidated by unexpected core ordering. TC and XDP hardware offload share one tracked program, making mutual exclusion important. Map operations require proper mutex protection and reject unsupported flags/types.

## Test/Build Signals
Build requires `CONFIG_BPF_SYSCALL=y` through the Makefile. Runtime test signals include debugfs knobs `bpf_bind_accept`, `bpf_bind_verifier_accept`, `bpf_tc_accept`, `bpf_xdpdrv_accept`, `bpf_xdpoffload_accept`, `bpf_map_accept`, visible bound-program directories, `bpf_offloaded_id` changes, verifier log text from netdevsim, and expected errors when debugfs gates reject operations.
