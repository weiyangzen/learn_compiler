# Research: sources/linux/include/net/tc_act/tc_sample.h

## Purpose
Defines private state and simple accessors for the TC sample action, which probabilistically exports packet samples.

## Important APIs/data structures
`struct tcf_sample` embeds `struct tc_action`, sampling rate, truncate flag, truncation size, RCU-protected psample group pointer, group number, and list node. Accessors are `tcf_sample_rate()`, `tcf_sample_truncate()`, and `tcf_sample_trunc_size()`.

## Control flow
Configuration binds an action to a psample group and sampling parameters. Execution samples packets according to `rate`, optionally truncates them, and emits them through psample.

## Dependencies
Depends on generic TC action APIs, UAPI sample definitions, and `net/psample.h`.

## Integration points
Integrates TC pipelines with packet sampling consumers and psample netlink groups.

## Risks
The psample group pointer is RCU-protected and must remain valid during emission. Truncation sizes must be validated so sampled packet copies are meaningful and safe.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_SAMPLE`. Runtime signals include sample rate behavior, truncation output, psample group lifecycle, and action stats/dump validation.
