# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_qdisc_fq.c

## Purpose
Defines BPF `struct_ops` programs for kernel extensibility testing, primarily TCP congestion-control or qdisc operations depending on the registered section set `.struct_ops, license, .maps, .maps, struct_ops/bpf_fq_enqueue`. The object validates that BPF callbacks can replace kernel operation tables and interact with helper/kfunc APIs.

## Important APIs/Data Structures
Sections: `.struct_ops`, `license`, `.maps`, `struct_ops/bpf_fq_enqueue`, `struct_ops/bpf_fq_dequeue`, `struct_ops/bpf_fq_reset`, `struct_ops/bpf_fq_init`, `struct_ops`. Maps/data: `fq_nonprio_flows` (BPF_MAP_TYPE_HASH, key __u64, value struct fq_stashed_flow); `fq_prio_flows` (BPF_MAP_TYPE_HASH, key __u64, value struct fq_stashed_flow). Functions/callbacks: `bpf_kptr_xchg_back`, `skbn_tstamp_less`, `fn_time_next_packet_less`, `fq_flows_add_head`, `fq_flows_add_tail`, `fq_flows_remove_front`, `fq_flows_is_empty`, `fq_flow_set_detached`, `fq_flow_is_detached`, `sk_listener`, `fq_new_flow`, `fq_classify`; plus 11 more; BPF_PROG-style wrappers: 5. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `Qdisc_ops`, `fq_bpf_data`, `skb_node`, `sk_buff`, `bpf_rb_node`, `fq_flow_node`, `bpf_list_node`, `bpf_rb_root`, `bpf_spin_lock`, `bpf_refcount`, `dequeue_nonprio_ctx`, `remove_flows_ctx`. Helper/kfunc calls observed: `bpf_for`, `bpf_for_each_map_elem`, `bpf_jiffies64`, `bpf_kptr_xchg`, `bpf_kptr_xchg_back`, `bpf_ktime_get_ns`, `bpf_list_pop_front`, `bpf_list_push_back`, `bpf_list_push_front`, `bpf_loop`, `bpf_map_delete_elem`, `bpf_map_lookup_elem`; plus 13 more.

## Control Flow
Kernel operation dispatch enters the exported `struct_ops` callbacks. The callbacks update per-connection or per-qdisc state, call allowed helpers/kfuncs, and return kernel-style status values that the user-space selftest compares with expected behavior.

## Dependencies
Includes: `vmlinux.h`, `errno.h`, `bpf/bpf_helpers.h`, `bpf_experimental.h`, `bpf_qdisc_common.h`. Defined macros: `NSEC_PER_USEC`, `NSEC_PER_SEC`, `NUM_QUEUE`, `FQ_GC_MAX`, `FQ_GC_AGE`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; experimental kfunc/list/kptr helpers.

## Integration Points
Registered through libbpf `struct_ops` support so the kernel calls BPF callbacks via an operation table. User-space tests compare registration success, callback counters, and behavior of sockets or qdiscs using the BPF implementation.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints; reference/lifetime rules are strict and verifier regressions often appear as load-time failures

## Test/Build Signals
successful clang/libbpf build must preserve section names `.struct_ops`, `license`, `.maps`, `struct_ops/bpf_fq_enqueue`, `struct_ops/bpf_fq_dequeue`; struct_ops registration and callback execution are the primary build/runtime signals.
