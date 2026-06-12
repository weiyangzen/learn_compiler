# Research: sources/linux/net/sched/act_police.c

## Purpose
`act_police.c` implements tc policing: packet acceptance or exceed handling based on MTU, byte rate, peak rate, packet rate, and optional estimator average rate. It enforces token-bucket style limits and returns configured conform or exceed actions.

## Important APIs/Data Structures
The action is registered as `act_police_ops`, kind `police`, ID `TCA_ID_POLICE`. Mutable configuration is an RCU-managed `struct tcf_police_params` containing rate/peak/pps configuration, burst limits, MTU, estimator threshold, conform result, and base action. Runtime token state is protected by `police->tcfp_lock`.

Important functions are `tcf_police_init()`, `tcf_police_mtu_check()`, `tcf_police_act()`, `tcf_police_dump()`, `tcf_police_act_to_flow_act()`, and `tcf_police_offload_act_setup()`.

## Control Flow
Initialization parses the TBF and optional rate-table, 64-bit rate, average-rate, result, and packet-rate attributes. It creates or replaces the action, validates control actions, constructs qdisc rate tables where needed, configures estimators, rejects incompatible pps and byte-rate combinations, allocates a new parameter block, initializes token state under the policer lock, and RCU-swaps parameters.

At runtime, the action updates stats, reads parameters under RCU, checks estimator average rate first, validates packet length against MTU, computes available byte, peak, or packet tokens using `ktime_get_ns()`, updates token state only when tokens remain nonnegative, and chooses either the conform result or exceed action. Overlimit and drop qstats are updated according to the path and final action.

## Dependencies
The module depends on qdisc rate tables, psched rate and packet-rate conversion helpers, generic estimators, GSO length validation, tc action core APIs, RCU, spinlocks, and flow action offload definitions.

## Integration Points
User space configures policers through `TCA_POLICE_*` attributes. Hardware offload maps to `FLOW_ACTION_POLICE` with exceed and not-exceed actions translated into flow action IDs, including goto and jump extended actions where allowed. Per-network registration integrates with tc action namespaces.

## Risks
Token accounting is concurrency-sensitive and serialized by a separate per-policer lock. The naming of conform/exceed paths is easy to misread because `p->action` is the exceed/default return while `p->tcfp_result` is used when checks pass. Packet-per-second and byte-per-second policing are mutually exclusive. Estimator-based policing requires an active estimator. GSO MTU validation uses MAC length semantics that differ on ingress.

## Test/Build Signals
Build signals include compilation with estimator, psched, and GSO helpers. Runtime tests should cover byte rate, peak rate, pps rate, MTU-only policing, estimator average-rate rejection, 64-bit rate dump, invalid pps/burst combinations, incompatible pps plus byte-rate config, action translation for offload, token refill over time, and qstats for overlimits and drops.
