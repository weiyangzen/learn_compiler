# Research: sources/linux/include/net/tc_act/tc_csum.h

## Purpose
Defines state and accessors for the TC checksum update action.

## Important APIs/data structures
`struct tcf_csum_params` stores checksum update flags, the configured action result, and RCU lifetime. `struct tcf_csum` embeds `struct tc_action` plus an RCU parameters pointer. `to_tcf_csum()` casts actions, and `tcf_csum_update_flags()` returns the active update mask.

## Control flow
Configuration replaces the RCU parameter block. Execution consults `update_flags` to decide which protocol checksums to recompute after packet edits.

## Dependencies
Includes generic TC action APIs, Linux integer types, and UAPI checksum action definitions from `linux/tc_act/tc_csum.h`.

## Integration points
Usually paired after actions that mutate packet headers, such as pedit, nat, mpls, or tunnel/VLAN transformations.

## Risks
Incorrect update flags can leave packets with invalid checksums or recompute fields unnecessarily. The accessor assumes the parameter pointer is valid under RCU.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_CSUM`. Runtime signals include TC pipelines that modify IP/TCP/UDP headers and verify checksum correctness after action replacement.
