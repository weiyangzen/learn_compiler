# Research: sources/linux/include/linux/sched/smt.h

## Purpose
Provides a static-key query for whether scheduler SMT support is active and declares architecture SMT update notification.

## Important APIs/Data Structures
Exports `sched_smt_present` and `sched_smt_active()` under `CONFIG_SCHED_SMT`, a false inline otherwise, plus `arch_smt_update()`.

## Control Flow
When SMT scheduling is configured, `sched_smt_active()` reads a static key so hot paths cheaply detect SMT presence. Architecture code calls `arch_smt_update()` when SMT topology/state changes.

## Dependencies
Includes `linux/static_key.h`; depends on `CONFIG_SCHED_SMT` and architecture topology updates.

## Integration Points
Used by scheduler topology, core scheduling, and architecture CPU hotplug/topology code to adapt behavior when sibling threads exist.

## Risks
Static key state must match actual topology or scheduler decisions may assume wrong SMT sharing. Disabled builds always report false.

## Test/Build Signals
Build with SCHED_SMT on/off. Runtime signals include SMT on/off topology changes and scheduler-domain flag validation.
