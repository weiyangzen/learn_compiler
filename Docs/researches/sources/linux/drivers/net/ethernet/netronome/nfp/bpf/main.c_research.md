# Research: sources/linux/drivers/net/ethernet/netronome/nfp/bpf/main.c

## Purpose
This file registers and initializes the NFP eBPF NIC app. It parses firmware BPF capabilities, creates the kernel BPF offload device, allocates per-vNIC BPF state, handles TC cls_bpf and XDP offload entry points, validates MTU constraints while BPF is active, and wires control-message receive paths.

## Important APIs and Data Structures
`app_bpf` is the exported `struct nfp_app_type` instance. Its callbacks include init/clean/start, MTU check, extra capability reporting, netdev offload registration, vNIC alloc/free, control-message receive, TC setup, map offload command handling, and XDP offload.

`nfp_bpf_maps_neutral_params` defines an rhashtable keyed by `struct bpf_map::id` for offload-neutral maps used by event output and JIT map-id replacement.

Capability parsing helpers fill `struct nfp_app_bpf`: `nfp_bpf_parse_cap_func()`, `nfp_bpf_parse_cap_adjust_head()`, `nfp_bpf_parse_cap_maps()`, `nfp_bpf_parse_cap_random()`, `nfp_bpf_parse_cap_qsel()`, `nfp_bpf_parse_cap_adjust_tail()`, `nfp_bpf_parse_cap_abi_version()`, and `nfp_bpf_parse_cap_cmsg_multi_ent()`.

Per-vNIC `struct nfp_bpf_vnic` stores the currently offloaded TC program plus firmware start/done offsets for relocation.

## Control Flow
Init allocates `struct nfp_app_bpf`, initializes CCM and neutral-map rhashtable, sets default ABI version 2, parses `_abi_bpf_capabilities`, chooses fixed ABI-v2 or capability-derived ABI-v3 control-message element sizes, optionally raises control MTU, and creates a BPF offload device.

Start verifies the app control channel MTU can carry at least one map operation and computes cache entry count if firmware supports multi-entry control messages.

Per-vNIC allocation validates ETH table/vNIC count consistency, allocates `struct nfp_bpf_vnic`, delegates NIC allocation, and reads firmware BPF start/done offsets.

TC setup only accepts `TC_SETUP_BLOCK` with `TC_SETUP_CLSBPF`, chain 0, `ETH_P_ALL`, direct-action mode without legacy actions, and BPF-capable firmware. It loads/replaces/removes the classifier through `nfp_net_bpf_offload()` and mirrors state in `bv->tc_prog` and `tc_offload_cnt`.

XDP offload checks firmware capability and ensures TC and XDP BPF are not both active on the same datapath unless replacing the same mode.

MTU changes are rejected when active offload may access beyond the hardware packet split boundary.

## Dependencies
The file depends on NFP firmware symbol mapping, NSP/NFFW/NFP app infrastructure, NFP net/port state, Linux TC cls_bpf offload structures, core BPF offload registration, and BPF capability/message definitions from `fw.h` and `main.h`.

## Integration Points
It is the app-level bridge between NFP driver framework and BPF-specific implementation. `offload.c` supplies `nfp_ndo_bpf()` and `nfp_net_bpf_offload()`. `cmsg.c` supplies control receive and MTU helpers. `verifier.c`/`jit.c` are registered indirectly through `nfp_bpf_dev_ops` when creating `bpf_dev`.

## Risks
Capability parsing trusts a firmware TLV stream after length validation; any ABI mismatch can disable or misconfigure helpers/maps. The app supports only little-endian eBPF-capable devices. TC restrictions are intentionally narrow, so changes in TC offload semantics may need corresponding validation updates. XDP and TC program coexistence is guarded by datapath control state and must avoid accidentally replacing a program of the other mode. MTU checking depends on verifier `max_pkt_offset` and firmware inline MTU reporting.

## Test/Build Signals
Build signals include successful linkage of `app_bpf`, BPF offload ops, CCM handlers, and TC setup callbacks. Runtime signals include capability parsing logs, BPF appearing in extra capabilities only when ABI matches, BPF offload device netdev register/unregister, TC cls_bpf direct-action attach/remove, XDP hardware offload attach/remove, MTU rejection with active BPF, and control channel MTU failures at app start.
