# Research: sources/linux/include/net/tc_act/tc_connmark.h

## Purpose
Declares private state for the TC connmark action, which copies connection-tracking marks into skb marks.

## Important APIs/data structures
`struct tcf_connmark_parms` holds a network namespace, conntrack zone, action result, and RCU head. `struct tcf_connmark_info` embeds `struct tc_action` and an RCU-protected parameters pointer. `to_connmark()` casts a generic action.

## Control flow
Configuration installs a parameter block under RCU. Execution reads the namespace and zone, looks up conntrack state, applies the mark behavior, and returns the configured action.

## Dependencies
Depends on `net/act_api.h`, RCU, `struct net`, and conntrack implementation details in the action source.

## Integration points
Integrates TC actions with netfilter conntrack metadata and skb mark consumers such as routing, policy, and classifiers.

## Risks
Zone and namespace must match the conntrack lookup context. Parameter replacement must preserve RCU lifetime. Builds without conntrack support need implementation-side guards to avoid unresolved dependencies.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_CONNMARK`. Runtime signals include TC connmark tests with multiple zones/namespaces, action replacement, and mark propagation to later classifiers.
