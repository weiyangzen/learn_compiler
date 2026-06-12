# Research: sources/linux/include/net/tc_act/tc_skbedit.h

## Purpose
Defines private state and helper predicates for the TC skbedit action, which edits skb metadata such as mark, priority, packet type, and queue mapping.

## Important APIs/data structures
`struct tcf_skbedit_params` stores action, flags, priority, mark/mask, queue mapping, mapping modulus, packet type, and RCU lifetime. `struct tcf_skbedit` embeds `struct tc_action`. Helpers identify specific edit modes and return mark, ptype, priority, and RX queue mapping; ingress flags distinguish TX and RX queue mapping.

## Control flow
Configuration installs metadata-edit parameters under RCU. Execution checks flags and updates skb metadata. Predicate helpers let offload and validation code identify exactly one requested edit mode.

## Dependencies
Depends on generic TC action APIs, UAPI skbedit definitions, RCU, and skb metadata fields.

## Integration points
Used in TC chains to set marks/priorities for routing/qdisc/classification, change packet type, or select queue mappings for device steering.

## Risks
`is_tcf_skbedit_with_flag()` requires `flags == flag`, so combinations are not treated as a single-mode match. Queue mapping interpretation depends on ingress/egress action flags. RCU parameter reads require valid action lifetime.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_SKBEDIT`. Runtime signals include mark, priority, ptype, TX/RX queue mapping, inherit-dsfield tests, and offload inspection.
