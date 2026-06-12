# Research: sources/linux/include/linux/soc/renesas/rcar-sysc.h

## Purpose
Declares Renesas R-Car system-controller CPU power control helpers.

## Important APIs/Data Structures
The APIs are `rcar_sysc_power_down_cpu(unsigned int cpu)` and `rcar_sysc_power_up_cpu(unsigned int cpu)`.

## Control Flow
CPU hotplug, suspend, or SMP bring-up code calls the helpers to power down or power up an indexed CPU through SYSC.

## Dependencies
Depends on the R-Car SYSC implementation and CPU numbering matching platform topology.

## Integration Points
Renesas power-management and SMP code use these functions for CPU power-domain transitions.

## Risks
Powering the wrong CPU or sequencing without cache/interrupt coordination can hang the system. Callers must coordinate with generic CPU hotplug state machines.

## Test/Build Signals
Build signals are R-Car SYSC users compiling. Runtime signals include CPU hotplug success, suspend/resume transitions, and no stuck CPUs during power-up/down tests.
