# Research: sources/linux/include/net/netns/core.h

## Purpose
Defines core networking per-namespace sysctl and accounting fields shared by protocol stacks.

## Important APIs/Data Structures
`struct netns_core` stores the core sysctl header, somaxconn, tx queue reselection, optmem max, txrehash, timestamp data policy, protocol memory bypass flag, optional per-CPU protocol-in-use counters, and optional RPS default CPU mask.

## Control Flow
Namespace initialization registers core sysctls and optional proc/RPS state. Socket and queueing paths read these values to enforce queue limits, memory limits, hashing behavior, and timestamp policy.

## Dependencies
Depends on sysctl headers, per-CPU protocol accounting, cpumasks, procfs, RPS, and SYSCTL conditionals.

## Integration Points
Embedded in `struct net` and used by socket core, protocol memory accounting, receive packet steering, and sysctl handlers.

## Risks
These fields are global to a namespace and can affect many protocol stacks. Optional members mean code must be feature-guarded. Hot-path sysctls should be read without unnecessary cacheline disruption.

## Test/Build Signals
Runtime signals include per-namespace sysctl changes taking effect, protocol in-use counters visible with procfs, and RPS default mask behavior when configured.
