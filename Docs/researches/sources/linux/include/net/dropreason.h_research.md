# Research: sources/linux/include/net/dropreason.h

## Purpose
`dropreason.h` defines the subsystem registry for core and extended skb drop reasons.

## Important APIs/data structures
It defines `enum skb_drop_reason_subsys`, `struct drop_reason_list`, the RCU-protected `drop_reasons_by_subsys` array, and registration APIs `drop_reasons_register_subsys` and `drop_reasons_unregister_subsys`.

## Control flow
Subsystems register a list of reason strings under a subsystem ID. Drop-reason lookup code reads the array under RCU to translate encoded drop reasons into names. Subsystems unregister when their reason provider is removed.

## Dependencies
It depends on core drop reasons from `dropreason-core.h`, RCU conventions, and subsystem headers such as qdisc/mac80211/openvswitch drop reason definitions.

## Integration points
This header connects core drop tracing with dynamically registered subsystem reason namespaces.

## Risks
Access must be RCU-protected due to dynamic registration. Subsystem enum IDs and encoded drop values must match the subsystem shift/mask rules from the core header.

## Test/build signals
Build signals include subsystem drop reason providers. Runtime validation should register/unregister subsystem lists and confirm trace/drop-monitor name resolution remains valid under RCU.
