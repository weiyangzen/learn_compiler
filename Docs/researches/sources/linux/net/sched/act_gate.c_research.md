# Research: sources/linux/net/sched/act_gate.c

## Purpose
This file implements the `gate` tc action, enforcing a time-based gate control list that permits or drops packets based on schedule entries and optional per-entry octet limits.

## Important APIs/Data Structures
- `tcf_gate_act()` checks the current gate state for each packet.
- `tcf_gate_init()` parses and installs gate schedules.
- `struct tcf_gate_params` stores base time, cycle time, clock ID, flags, priority, and entry list.
- `struct tcfg_gate_entry` stores gate state, interval, IPV, and max octets.
- `gate_timer_func()` advances the active schedule entry with an hrtimer.
- `act_gate_ops` registers kind `"gate"` and offload setup.

## Control Flow
Initialization parses action parameters and nested entry lists, reuses old entries on replace when no new list is supplied, resolves clock IDs, computes cycle time from entries if omitted, swaps params under lock/RCU, sets pending/open state, initializes or restarts the hrtimer, and schedules the first transition. Runtime updates stats, returns the configured action while pending, drops when closed, enforces max-octet limits when configured, and records overlimit/drop stats.

## Dependencies
The file depends on hrtimers, kernel time offsets, tc action APIs, netlink nested attributes, RCU parameter cleanup, list management, and flow offload gate structures.

## Integration Points
Built by `CONFIG_NET_ACT_GATE`, it registers as `"gate"` and can export schedule data to hardware through `FLOW_ACTION_GATE`.

## Risks
Timer reconfiguration is sensitive to basetime, clock ID, and time offset changes. Empty schedules are invalid for new actions. Concurrent timer/action/replace paths rely on `tcf_lock` and RCU cleanup.

## Test/Build Signals
Build with `CONFIG_NET_ACT_GATE`. Runtime tests should cover schedule parsing, clock IDs, replace with old/new entries, pending/open/closed transitions, octet limits, dump output, offload entry duplication/destruction, and module cleanup.
