# Research: sources/linux/include/net/act_api.h

## Purpose
This header defines the public in-kernel API for traffic-control actions used by classifiers and qdiscs. It covers action objects, per-net IDR management, action operation tables, stats helpers, hardware offload hooks, action initialization/dumping/execution, and optional behavior under `CONFIG_NET_CLS_ACT`.

## Important APIs and Data Structures
`struct tc_action` stores action ops, type/index, ref and bind counts, action result, timing, software and hardware byte/packet stats, drop/overlimit counters, rate estimator, lock, percpu stats, user cookie, goto chain, flags, hardware stats state, and in-hardware count. `struct tc_action_ops` defines callbacks for act, dump, cleanup, lookup, init, walk, stats update, fill size, associated device/sample group lookup, and offload setup. `struct tcf_idrinfo` and `struct tc_action_net` manage per-net action IDRs. Helpers update timestamps, dump timing, translate hardware stats flags, update bstats/qstats, register/unregister actions, initialize/destroy/execute/dump actions, and handle reoffload.

## Control Flow
Action modules register `tc_action_ops` with per-net operations. Netlink action creation calls load/init paths, which allocate or find IDR entries and populate action arrays. Packet processing invokes `tcf_action_exec()` to run action callbacks under classifier/qdisc context. Dump paths serialize action state and stats. Cleanup releases IDR entries and action references.

## Dependencies
The header depends on refcounting, flow offload, scheduler/generic qdisc structures, packet scheduler uAPI, net namespaces, and netns generic storage. Many declarations are compiled only with `CONFIG_NET_CLS_ACT`; some offload behavior depends on `CONFIG_INET`.

## Integration Points
It integrates tc filters, qdiscs, netlink action configuration, per-network namespace lifecycle, flow offload callbacks, hardware statistics, and module aliases for action autoloading.

## Risks
Reference and bind counts must match IDR lifecycle or actions can leak or disappear while still bound. Stats paths mix percpu and locked global storage. Hardware offload flags must match driver capabilities. Conditional stubs can make code compile without action support while silently disabling reoffload behavior.

## Test and Build Signals
Build coverage should include `CONFIG_NET_CLS_ACT`, action modules, and offload-capable configurations. Runtime signals include action create/replace/delete via netlink, packet action execution, accurate software/hardware stats dumps, goto-chain control action validation, module autoload aliases, and namespace teardown freeing IDR state.
