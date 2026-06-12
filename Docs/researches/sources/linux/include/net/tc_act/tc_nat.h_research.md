# Research: sources/linux/include/net/tc_act/tc_nat.h

## Purpose
Declares private state for the legacy TC NAT action that rewrites IPv4 addresses according to a mask.

## Important APIs/data structures
`struct tcf_nat_parms` stores action result, old address, new address, mask, flags, and RCU lifetime. `struct tcf_nat` embeds `struct tc_action` and an RCU parameters pointer. `to_tcf_nat()` casts a generic TC action.

## Control flow
Configuration creates or replaces the NAT parameter block. Execution matches packet addresses using `old_addr` and `mask`, rewrites to `new_addr`, updates checksums in implementation code, and returns the configured action.

## Dependencies
Depends on Linux types, generic TC action APIs, RCU, IPv4 header manipulation, and checksum helpers outside this header.

## Integration points
Used by TC action chains that perform simple stateless IPv4 NAT, often combined with checksum repair and classifiers.

## Risks
Mask/address interpretation must be exact or unrelated traffic may be rewritten. Checksum updates are required after address changes. RCU parameter replacement must be safe for concurrent packet execution.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_NAT`. Runtime signals include IPv4 rewrite tests, checksum validation, action replacement, and interaction with later TC actions.
