# Research: sources/linux/include/net/tc_act/tc_gate.h

## Purpose
Defines private state and accessors for the TC gate action, which opens and closes forwarding according to a time schedule.

## Important APIs/data structures
`struct action_gate_entry` is the exported schedule entry shape. `struct tcfg_gate_entry` is the linked-list internal entry. `struct tcf_gate_params` stores priority, base time, cycle time, extension, flags, clock id, entry count, entry list, and RCU lifetime. `struct tcf_gate` embeds `struct tc_action`, current gate state, close time, octet counters, next entry, hrtimer, and timekeeping offset. Accessors include `tcf_gate_prio()`, `tcf_gate_basetime()`, `tcf_gate_cycletime()`, `tcf_gate_cycletimeext()`, `tcf_gate_num_entries()`, and `tcf_gate_get_list()`.

## Control flow
Configuration builds an RCU parameter block with a schedule list. Execution and dump paths read it under the action lock. The hrtimer advances `next_entry`, updates open/closed state and octet limits, and action execution permits or blocks packets based on the current state.

## Dependencies
Depends on `net/act_api.h`, UAPI gate action definitions, lists, RCU, hrtimers, and kernel timekeeping offsets.

## Integration points
Integrates TC with time-aware traffic gating and taprio-like scheduling concepts, and exposes schedule data to dump/offload paths.

## Risks
Schedule list length must match `num_entries`; `tcf_gate_get_list()` returns `NULL` if inconsistent. Accessors assume the action lock is held. Timer state, clock selection, and octet accounting are sensitive to races and time conversion mistakes.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_GATE`. Runtime signals include scheduled open/close transitions, dump of gate entries, base/cycle time behavior, max-octet enforcement, and timer cleanup on action deletion.
