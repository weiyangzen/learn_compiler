# Research: sources/linux/drivers/thermal/gov_power_allocator.c

## Purpose
This governor implements the Intelligent Power Allocation style controller. It uses PID control to compute a power budget and distributes that budget among power-aware cooling devices.

## Important APIs/Data Structures
`struct power_allocator_params` stores PID gains, integral state, trip pointers, actor buffers, and sustainable power. `struct power_actor` records requested, granted, weighted, and max power for each valid thermal instance. The registered governor is `thermal_gov_power_allocator`.

## Control Flow
Bind allocates parameters, finds the switch-on and control trips, validates power actors, allocates buffers, and estimates PID constants. Manage grants maximum power below the switch-on trip, does nothing without a control trip, or calls `allocate_power()`. Allocation gathers actor requests, runs `pid_controller()`, divides power by weighted requests and max power, then updates cooling-device states through `power2state` and thermal-cdev updates.

## Dependencies
The file depends on thermal core internals, power-aware cooling callbacks, `thermal_zone_params`, slab allocation, and IPA tracepoints.

## Integration Points
It is most useful with cooling devices from `cpufreq_cooling.c` or `devfreq_cooling.c` that implement `get_requested_power`, `state2power`, and `power2state`. Thermal-zone trips and sustainable-power parameters strongly shape behavior.

## Risks
Cooling devices without power callbacks cannot participate. Bad sustainable power, trip placement, or weights can destabilize the PID loop. Rebinding and instance weight changes require buffer and weight recalculation.

## Test/Build Signals
Build with `CONFIG_THERMAL_GOV_POWER_ALLOCATOR`. Runtime signals include IPA tracepoints, nonzero power-actor requests, stable target temperatures near the control trip, and graceful behavior when no power actors are bound.
