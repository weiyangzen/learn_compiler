# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_qdisc_common.h

## Purpose
Tests BPF qdisc `struct_ops` behavior by defining enqueue/dequeue/init/reset style callbacks and shared constants for qdisc selftests.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: `qdisc_skb_cb`, `qdisc_pkt_len`; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `bpf_sk_buff_ptr`, `qdisc_skb_cb`, `sk_buff`. Helper/kfunc calls observed: none declared in this file.

## Control Flow
The qdisc callbacks form the lifecycle: init creates or links queue state, enqueue stores packets or drops them, dequeue selects the next packet, and reset/destroy drains kptr/list state. Failure fixtures intentionally omit or misuse pieces to test verifier or registration checks.

## Dependencies
Includes: none declared in this file. Defined macros: `_BPF_QDISC_COMMON_H`, `NET_XMIT_SUCCESS`, `NET_XMIT_DROP`, `NET_XMIT_CN`, `TC_PRIO_CONTROL`, `TC_PRIO_MAX`, `private`. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Included directly by listed BPF selftest sources; it has no standalone attach point but affects compilation, verifier expectations, and generated BTF for consumers.

## Risks
context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
struct_ops registration and callback execution are the primary build/runtime signals.
