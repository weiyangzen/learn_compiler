# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_qdisc_fifo.c

## Purpose
Defines BPF `struct_ops` programs for kernel extensibility testing, primarily TCP congestion-control or qdisc operations depending on the registered section set `license, struct_ops/bpf_fifo_enqueue, struct_ops/bpf_fifo_dequeue, struct_ops/bpf_fifo_init, struct_ops/bpf_fifo_reset`. The object validates that BPF callbacks can replace kernel operation tables and interact with helper/kfunc APIs.

## Important APIs/Data Structures
Sections: `license`, `struct_ops/bpf_fifo_enqueue`, `struct_ops/bpf_fifo_dequeue`, `struct_ops/bpf_fifo_init`, `struct_ops/bpf_fifo_reset`, `struct_ops`, `.struct_ops`. Maps/data: no BPF map definition in this file. Functions/callbacks: `bpf_for`; BPF_PROG-style wrappers: 5. Globals and knobs: `_license`, `init_called`. Kernel/user visible structs or local type references: `skb_node`, `sk_buff`, `bpf_list_node`, `bpf_spin_lock`, `bpf_list_head`, `Qdisc`, `bpf_sk_buff_ptr`, `nlattr`, `netlink_ext_ack`, `Qdisc_ops`. Helper/kfunc calls observed: `bpf_for`, `bpf_kfree_skb`, `bpf_kptr_xchg`, `bpf_list_pop_front`, `bpf_list_push_back`, `bpf_obj_drop`, `bpf_obj_new`, `bpf_qdisc_bstats_update`, `bpf_qdisc_skb_drop`, `bpf_spin_lock`, `bpf_spin_unlock`.

## Control Flow
Kernel operation dispatch enters the exported `struct_ops` callbacks. The callbacks update per-connection or per-qdisc state, call allowed helpers/kfuncs, and return kernel-style status values that the user-space selftest compares with expected behavior.

## Dependencies
Includes: `vmlinux.h`, `bpf_experimental.h`, `bpf_qdisc_common.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; experimental kfunc/list/kptr helpers.

## Integration Points
Registered through libbpf `struct_ops` support so the kernel calls BPF callbacks via an operation table. User-space tests compare registration success, callback counters, and behavior of sockets or qdiscs using the BPF implementation.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints; reference/lifetime rules are strict and verifier regressions often appear as load-time failures

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `struct_ops/bpf_fifo_enqueue`, `struct_ops/bpf_fifo_dequeue`, `struct_ops/bpf_fifo_init`, `struct_ops/bpf_fifo_reset`, `struct_ops`; struct_ops registration and callback execution are the primary build/runtime signals.
