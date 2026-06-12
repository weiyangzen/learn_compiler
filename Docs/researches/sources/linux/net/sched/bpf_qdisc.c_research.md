# Research: sources/linux/net/sched/bpf_qdisc.c

## Purpose
`bpf_qdisc.c` exposes `struct Qdisc_ops` as a BPF struct-ops target. It allows BPF programs to implement qdisc enqueue, dequeue, init, reset, and destroy callbacks while constraining verifier access and providing qdisc-specific kfuncs.

## Important APIs/Data Structures
The central object is `bpf_Qdisc_ops`, a `struct bpf_struct_ops` named `Qdisc_ops`. Private qdisc data is `struct bpf_sched_data`, currently holding a `qdisc_watchdog`. `struct bpf_sk_buff_ptr` wraps an skb pointer for BPF-visible drop lists.

Important functions include verifier hooks `bpf_qdisc_is_valid_access()`, `bpf_qdisc_btf_struct_access()`, `bpf_qdisc_gen_prologue()`, and `bpf_qdisc_gen_epilogue()`, kfuncs such as `bpf_skb_get_hash()`, `bpf_kfree_skb()`, `bpf_qdisc_skb_drop()`, `bpf_qdisc_watchdog_schedule()`, and `bpf_qdisc_bstats_update()`, and struct-ops lifecycle hooks `bpf_qdisc_init_member()`, `bpf_qdisc_reg()`, `bpf_qdisc_unreg()`, and `bpf_qdisc_validate()`.

## Control Flow
Verifier setup restricts BPF writes to selected `Qdisc` fields (`limit`, queue length, qstats) and selected `sk_buff` fields (`tstamp`, qdisc cb data). For enqueue callbacks, the third argument can be treated as a trusted `bpf_sk_buff_ptr`. Prologue generation for `.init` injects a call to `bpf_qdisc_init_prologue()`, which initializes the watchdog and rejects unsupported non-root/non-mq parents. Epilogue generation for `.reset` and `.destroy` injects watchdog cancellation.

Kfunc registration uses context filtering so enqueue-only helpers, dequeue-only helpers, and common helpers are available only where valid. Struct-ops initialization fills kernel-controlled members such as `priv_size`, `peek`, and `id`; validation requires all five main callbacks. Late init registers kfunc IDs, skb destructor kfunc metadata, and the BPF struct ops type.

## Dependencies
This file depends on BPF verifier internals, BTF IDs, struct-ops registration, qdisc core APIs, qdisc watchdogs, skb ownership/drop helpers, dynptr-from-skb support, and module late init. It is not a tc action and does not use tc action IDR/pernet registration.

## Integration Points
The integration point is BPF `STRUCT_OPS` programs targeting `Qdisc_ops`. Kernel qdisc registration is performed by `register_qdisc()` when a BPF link is attached, and unregistration by `unregister_qdisc()`. Kfunc sets integrate with the verifier through `register_btf_kfunc_id_set()`, and skb destructor handling integrates through `register_btf_id_dtor_kfuncs()`.

## Risks
Verifier access policy is security-critical; allowing writes to the wrong `Qdisc` or `sk_buff` fields could corrupt scheduler state. Generated prologue and epilogue instruction offsets must match the callback context layout. Kfunc filtering must prevent enqueue-only drop-list helpers from being used in dequeue or lifecycle callbacks. Parent qdisc restrictions are enforced in a hidden prologue, so init behavior depends on generated code being present.

## Test/Build Signals
Build signals include successful BTF ID generation and late init registration of kfuncs, destructor kfuncs, and `Qdisc_ops` struct ops. Runtime tests should load valid and invalid BPF qdisc struct-ops programs, verify required callbacks, exercise enqueue/dequeue kfunc availability, test denied field writes, confirm watchdog scheduling and cancellation, validate root or mq parent restrictions, and ensure qdisc registration/unregistration through BPF links.
