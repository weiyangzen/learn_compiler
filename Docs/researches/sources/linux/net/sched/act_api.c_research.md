# Research: sources/linux/net/sched/act_api.c

## Purpose
This file implements the shared traffic-control action API. It provides action registration, per-net action storage, netlink create/get/delete/dump handling, action execution, statistics, cookies, IDR lifetime management, and hardware offload coordination.

## Important APIs/Data Structures
- `tcf_register_action()` and `tcf_unregister_action()` publish `struct tc_action_ops` implementations.
- `tcf_action_init()`, `tcf_action_init_1()`, and `tc_action_load_ops()` parse netlink action lists and instantiate actions.
- `tcf_action_exec()` runs action arrays and handles pipe, repeat, jump, and goto-chain control flow.
- `tcf_idr_check_alloc()`, `tcf_idr_create()`, `tcf_idr_insert_many()`, `tcf_idr_release()`, and `tcf_idrinfo_destroy()` manage action indexes and references.
- `tcf_action_update_stats()` and `tcf_action_copy_stats()` handle software and hardware statistics.
- `tcf_dev_queue_xmit()` optionally routes xmit through fragmentation support when `tcf_frag_xmit_count` is enabled.

## Control Flow
Module initialization registers RTNL handlers for `RTM_NEWACTION`, `RTM_DELACTION`, and `RTM_GETACTION`. New-action netlink requests parse nested action attributes, load action modules by kind if necessary, initialize each action through its ops, check offload flags, offload standalone actions when requested, commit all IDR insertions together, and notify listeners. Get/delete paths resolve action kind/index, dump or delete referenced actions, and support kind-wide flushes. Execution walks the action list, skips software-disabled actions, limits `TC_ACT_REPEAT` and jump loops, resolves goto-chain targets, and stops when an action returns anything other than `TC_ACT_PIPE`.

## Dependencies
The file depends on rtnetlink, netlink attribute parsing, per-net subsystem registration, IDR, RCU, module loading, flow offload, stats estimators, classifier chains, skb/qdisc helpers, and optional INET fragmentation hooks.

## Integration Points
Every action implementation in this work item registers through this API and uses its IDR/reference helpers. Classifiers call `tcf_action_init()` to bind action lists and `tcf_action_exec()` to run them. Drivers and indirect blocks interact through the offload helper path and reoffload callback.

## Risks
The most sensitive areas are action lifetime and concurrent create/delete races, temporary `ERR_PTR(-EBUSY)` IDR reservations, module reference balance, RCU cookie/goto-chain cleanup, offload skip flag consistency, and bounded action graph execution. Batch creation must remain all-or-nothing until `tcf_idr_insert_many()`.

## Test/Build Signals
Build requires `CONFIG_NET_CLS_ACT` for `act_api.o`. Tests should cover standalone and bound actions, module autoload retry, replace/exclusive behavior, delete/flush/get/dump netlink paths, terse/large dumps, cookies, stats and hardware stats updates, skip-sw/skip-hw validation, goto-chain, jump/repeat limits, and reoffload add/delete callbacks.
