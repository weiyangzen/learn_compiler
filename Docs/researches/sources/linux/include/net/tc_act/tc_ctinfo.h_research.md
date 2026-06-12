# Research: sources/linux/include/net/tc_act/tc_ctinfo.h

## Purpose
Defines private state for the TC ctinfo action, which derives packet DSCP or marks from conntrack metadata.

## Important APIs/data structures
`struct tcf_ctinfo_params` stores namespace, action, DSCP and cpmark masks, zone, mode bits, shift, and RCU lifetime. `struct tcf_ctinfo` embeds `struct tc_action`, the RCU parameters pointer, and atomic counters for DSCP set/error and cpmark set. Mode flags are `CTINFO_MODE_DSCP` and `CTINFO_MODE_CPMARK`.

## Control flow
Configuration installs mask/mode parameters. Execution reads conntrack state in the selected zone, applies DSCP and/or mark restoration, updates counters, and returns the configured action.

## Dependencies
Depends on generic TC action infrastructure, RCU, atomics, `struct net`, and conntrack behavior implemented outside this header.

## Integration points
Used in TC pipelines that preserve QoS or mark state through conntrack, commonly after NAT or on ingress restoration paths.

## Risks
Mask and shift values must align with the conntrack mark layout. Counter updates need to reflect real success/error conditions. RCU parameter replacement must not race with execution.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_CTINFO`. Runtime signals include DSCP restoration, cpmark restoration, statistics dumps, and behavior across conntrack zones.
