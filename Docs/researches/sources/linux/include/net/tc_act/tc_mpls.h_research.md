# Research: sources/linux/include/net/tc_act/tc_mpls.h

## Purpose
Defines private state and accessors for the TC MPLS action, which pushes, pops, modifies, or decrements MPLS labels.

## Important APIs/data structures
`struct tcf_mpls_params` stores MPLS action, label, TC action result, traffic class, TTL, bottom-of-stack value, protocol, and RCU lifetime. Sentinel constants mark unset TC, BOS, and label values. `struct tcf_mpls` embeds `struct tc_action`. Accessors return action, protocol, label, TC, BOS, and TTL.

## Control flow
Configuration installs an RCU parameter block. Execution reads the active MPLS parameters and mutates the packet stack accordingly. Dump/offload paths use the inline accessors under RCU.

## Dependencies
Depends on UAPI MPLS action definitions, generic TC action infrastructure, RCU, and MPLS packet handling in implementation code.

## Integration points
Used in TC pipelines that impose, remove, or edit MPLS labels and in driver offload conversion.

## Risks
Unset sentinel values must not be mistaken for real label fields. Protocol and BOS handling affects packet parsing after MPLS operations. RCU parameter reads require a valid action lifetime.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_MPLS`. Runtime signals include MPLS push/pop/modify/decrement tests, offload dumps, and packet parser correctness after label edits.
