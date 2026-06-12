# Research: sources/linux/net/sched/cls_bpf.c

## Purpose
`cls_bpf.c` implements the `bpf` traffic-control classifier. It runs classic BPF bytecode or eBPF `BPF_PROG_TYPE_SCHED_CLS` programs to classify packets, optionally lets direct-action BPF return tc action codes, and supports hardware offload of BPF classifiers.

## Important APIs/data structures
The module registers `cls_bpf_ops` with kind `"bpf"`. Its main methods are `cls_bpf_classify`, `cls_bpf_init`, `cls_bpf_destroy`, `cls_bpf_get`, `cls_bpf_change`, `cls_bpf_delete`, `cls_bpf_walk`, `cls_bpf_reoffload`, `cls_bpf_dump`, and `cls_bpf_bind_class`.

`struct cls_bpf_head` owns the program list and handle IDR. `struct cls_bpf_prog` stores the `bpf_prog`, result class, direct-action flag, generic flags (`skip_hw`, `skip_sw`, in-hardware state), hardware count, action extensions, handle, classic BPF instruction copy, optional BPF name, parent proto, and deferred cleanup work.

## Control flow
Classification iterates programs in list order. For each program it seeds `qdisc_skb_cb(skb)->tc_classid`, honors `skip_sw`, runs the BPF program with ingress MAC-header adjustment when needed, normalizes timestamp metadata, then either interprets the return as a direct tc action or as a class ID / match indication followed by `tcf_exts_exec`.

`cls_bpf_change` parses options, allocates or validates the handle, requires exactly one of classic BPF ops or eBPF fd, validates tc actions, accepts direct-action and generic skip flags, loads a classic program with `bpf_prog_create` or obtains an eBPF program with `bpf_prog_get_type_dev`, binds the class ID, attempts hardware offload, then publishes the new program with RCU list replacement or insertion. Delete and destroy paths stop hardware offload, remove IDR/list entries, unbind class state, and free BPF/action resources after RCU work when needed.

## Dependencies
This file depends on BPF core APIs (`bpf_prog_run_data_pointers`, `bpf_prog_create`, `bpf_prog_get_type_dev`, `bpf_prog_put`, `bpf_prog_destroy`), tc action extension APIs, class binding helpers, IDR, RCU lists, rtnetlink, and offload helpers from `cls_api.c` such as `tc_setup_cb_add`, `tc_setup_cb_replace`, `tc_setup_cb_destroy`, `tc_setup_cb_call`, and `tc_setup_cb_reoffload`.

## Integration points
Userspace provides programs through `TCA_BPF_OPS_LEN`/`TCA_BPF_OPS` or `TCA_BPF_FD`, with optional `TCA_BPF_NAME`, `TCA_BPF_CLASSID`, `TCA_BPF_FLAGS`, and `TCA_BPF_FLAGS_GEN`. Hardware drivers see `TC_SETUP_CLSBPF` requests carrying `tc_cls_bpf_offload`. `tcf_block_netif_keep_dst` is requested for eBPF programs whose verifier metadata says destination information is needed.

## Risks
Direct-action mode changes return-code semantics: invalid BPF action returns are coerced to `TC_ACT_UNSPEC`, while non-direct mode treats zero as no match and nonnegative non-`-1` values as class IDs. Skip-sw handling depends on successful hardware offload; otherwise a skip-sw filter would silently not run, so the code rejects programs not marked in hardware.

Hardware replace paths must roll back failed offloads and keep old/new `gen_flags` compatible. Resource lifetime spans BPF program references, copied classic instructions, action extensions, class binding, and RCU deletion. In this repository snapshot, `cls_bpf_free_parms()` contains a duplicated `else`, and `cls_bpf_dump_bpf_info()` starts with an extra `{`; those are concrete compile-risk signals in the listed source.

## Test/build signals
Build signals include compiling with tc BPF enabled, both classic and eBPF paths, and hardware offload structs available. Runtime signals include adding classic BPF bytecode, adding an eBPF fd with `BPF_PROG_TYPE_SCHED_CLS`, direct-action return-code tests, classid-return tests, `skip_hw` and `skip_sw` behavior, dump output for BPF ID/tag/name or classic instructions, replacement by handle, and driver offload add/replace/destroy/reoffload paths.
