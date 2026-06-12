# Research: sources/linux/include/linux/group_cpus.h

## Purpose
This header declares a helper for splitting online CPUs into evenly distributed CPU masks.

## Important APIs/Data Structures
`group_cpus_evenly(unsigned int numgrps, unsigned int *nummasks)` returns an array of `struct cpumask` groups and reports how many masks were created through `nummasks`.

## Control Flow
Callers request a target number of groups. The implementation allocates and fills CPU masks, attempting even CPU distribution, then returns the mask array for caller use and cleanup according to the implementation contract.

## Dependencies
The header depends on kernel and CPU mask definitions through `<linux/kernel.h>` and `<linux/cpu.h>`.

## Integration Points
Drivers or subsystems that need IRQ queue, workqueue, or hardware resource affinity groups can use the helper to derive balanced CPU masks.

## Risks
Callers must handle allocation failure and the actual `nummasks` value. CPU hotplug can make static grouping stale if callers do not refresh masks when topology changes.

## Test/Build Signals
Build signals include users compiling against CPU mask APIs. Runtime signals include balanced masks for different `numgrps` values, correct handling of offline CPUs, and graceful failure when allocation is impossible.
