# Research: sources/linux/include/net/netfilter/nf_conntrack_bpf.h

## Purpose
This header declares BPF-facing conntrack and NAT registration hooks.

## Important APIs and Data Structures
`struct nf_conn___init` represents an initialization-only BPF view of `nf_conn`. APIs register and clean up conntrack BPF kfuncs when enabled, and register NAT BPF hooks when NAT support is enabled. Disabled stubs return success or no-op as appropriate.

## Control Flow
During subsystem init, conntrack and NAT register their BPF interfaces; cleanup unregisters them. Conditional stubs keep init code simple across feature matrices.

## Dependencies
It depends on BPF support, conntrack core types, optional `CONFIG_NF_CONNTRACK` and `CONFIG_NF_NAT`, and kfunc registration implementation.

## Integration Points
It integrates BPF programs with conntrack/NAT helper functionality.

## Risks
The BPF-visible struct must not expose mutable kernel internals incorrectly. Stub behavior must not make callers assume NAT kfuncs exist when NAT is disabled.

## Test and Build Signals
Build signals include BPF with conntrack/NAT enabled and disabled combinations. Runtime signals include successful kfunc registration and BPF programs resolving supported conntrack/NAT helpers.
