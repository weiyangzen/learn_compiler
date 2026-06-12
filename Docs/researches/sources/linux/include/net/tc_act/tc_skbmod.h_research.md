# Research: sources/linux/include/net/tc_act/tc_skbmod.h

## Purpose
Declares private state for the TC skbmod action, which modifies Ethernet-layer skb fields.

## Important APIs/data structures
`struct tcf_skbmod_params` stores RCU lifetime, operation flags, action result, destination MAC, EtherType, and source MAC. `struct tcf_skbmod` embeds `struct tc_action` and an RCU parameters pointer. `to_skbmod()` casts a generic action.

## Control flow
Configuration installs requested Ethernet modifications. Execution checks flags and rewrites selected MAC addresses or EtherType before returning the configured action.

## Dependencies
Depends on generic TC action APIs, UAPI skbmod definitions, Ethernet address constants, and RCU.

## Integration points
Used in TC pipelines before redirect/mirror, VLAN, or device transmit paths where L2 header metadata needs modification.

## Risks
Operation flags must match initialized fields. Rewriting L2 headers can break neighbor/device expectations if used on inappropriate packets. RCU replacement must be safe during packet execution.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_SKBMOD`. Runtime signals include source/destination MAC rewrite, EtherType rewrite, action replacement, and packet capture validation.
