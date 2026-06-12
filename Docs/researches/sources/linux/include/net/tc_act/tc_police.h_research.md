# Research: sources/linux/include/net/tc_act/tc_police.h

## Purpose
Defines private state and accessors for the TC police action, which enforces byte and packet rate limits with token buckets.

## Important APIs/data structures
`struct tcf_police_params` stores configured result, EWMA rate, MTU, byte/packet bursts, rate/peak/pps rate configs and presence flags, plus RCU lifetime. `struct tcf_police` embeds `struct tc_action`, the parameters pointer, a cacheline-aligned lock, current token counters, and last update time. `struct tc_police_compat` preserves the older policer layout. Accessors expose rates, bursts, MTU, peak rate, EWMA rate, and overhead.

## Control flow
Configuration installs parameters. Packet execution updates token counters under `tcfp_lock`, compares packet size or packet rate against configured buckets, and returns conform/exceed actions. Dump/offload paths read protected parameters via accessors while holding the action lock.

## Dependencies
Depends on TC action APIs, psched rate configuration types, RCU, spinlocks, and division helpers.

## Integration points
Used by classifiers and action chains for traffic policing, and by hardware offload code that needs rate/burst metadata.

## Risks
Burst conversion uses nanosecond-based formulas and can overflow if types or units change. Accessors assume the TC action lock is held. Token updates are stateful and must be serialized to avoid allowing excess traffic.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_POLICE`. Runtime signals include byte-rate, peak-rate, packet-rate, MTU, conform/exceed action tests, stats accounting, and offload parameter dumps.
