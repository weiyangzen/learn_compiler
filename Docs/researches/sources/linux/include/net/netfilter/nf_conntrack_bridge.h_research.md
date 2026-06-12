# Research: sources/linux/include/net/netfilter/nf_conntrack_bridge.h

## Purpose
This header defines registration for bridge-specific conntrack hook information.

## Important APIs and Data Structures
`struct nf_ct_bridge_info` stores a pointer to hook operations and a hook count. APIs register and unregister that bridge conntrack information.

## Control Flow
Bridge conntrack code builds a hook-op array, registers it through this interface, and unregisters during module cleanup.

## Dependencies
It depends on netfilter hook operation declarations and bridge conntrack implementation.

## Integration Points
It integrates bridge packet paths with conntrack hook registration without exposing the full hook implementation here.

## Risks
The hook array and count must remain valid while registered. Double registration or unregister ordering mistakes can leave dangling hook pointers.

## Test and Build Signals
Build signals are bridge conntrack builds. Runtime signals include bridge packets traversing registered conntrack hooks and clean unregister on module removal.
