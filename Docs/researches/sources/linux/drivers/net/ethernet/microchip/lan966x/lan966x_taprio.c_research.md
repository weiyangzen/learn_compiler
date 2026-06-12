# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_taprio.c

## Purpose

`lan966x_taprio.c` implements hardware offload for the TAPRIO time-aware shaper. It validates schedules, manages per-port TAS list slots, allocates shared gate-control-list entries, programs base time and cycle time, transitions hardware list states, updates guard-band link-speed metadata, and shuts down schedules safely.

## Important APIs/Data Structures

- `lan966x_taprio_add()` installs a `struct tc_taprio_qopt_offload` schedule.
- `lan966x_taprio_del()` removes any active/pending schedule for a port.
- `lan966x_taprio_speed_set()` writes the per-port TAS profile link speed used for guard-band calculation.
- `lan966x_taprio_init()` initializes global TAS timing and per-port profile numbers.
- `lan966x_taprio_deinit()` tears down schedules on all present ports.
- Internal enums describe supported link speeds, TAS list states, and GCL commands.
- Constants define two TAS list entries per port, 256 total GCL entries, 1 us minimum intervals/cycles, and less-than-1-second maximum intervals/cycles.

## Control Flow

Schedule replacement starts with `lan966x_taprio_check()`, which rejects unsupported cycle extensions, too many entries, invalid cycle/interval ranges, unsupported commands, total interval time above one second, and cycle time shorter than the sum of intervals.

`lan966x_taprio_find_list()` inspects the two per-port TAS list slots. It prefers replacing a pending list, otherwise uses an admin list, and records any currently operating list as obsolete so hardware can transition smoothly. If both slots are busy, it returns `-ENOSPC`.

`lan966x_taprio_gcl_setup()` computes free GCL entries by traversing all non-admin lists across all ports, selects a free base entry, and writes a circular linked list of GCL entries. Each entry stores gate state, scheduler position, operation type, port profile, next-entry pointer, and interval.

Base time is adjusted by `lan966x_taprio_new_base_time()`. It reads the PHC, ensures the programmed base time is at least two cycles in the future, and rolls old base times forward by cycle increments when needed. `lan966x_taprio_add()` writes base time, cycle time, obsolete list index, and moves the selected list to ADVANCING.

Shutdown repeatedly moves pending or operating lists toward ADMIN state, waits up to the timeout, and restores all queues open if an operating list might have stopped while gates were closed.

## Dependencies

- `lan966x_main.h` for driver structures, register access, constants, and TC declarations.
- QSYS TAS register macros from `lan966x_regs.h`.
- PTP support through `lan966x_ptp_gettime64()` and `lan966x_ptp_get_period_ps()`.
- Linux TC TAPRIO offload structures and time helpers.

## Integration Points

- `lan966x_tc.c` dispatches `TC_SETUP_QDISC_TAPRIO` replace/destroy commands to this file.
- `lan966x_port_link_up()` calls `lan966x_taprio_speed_set()` whenever the link speed changes.
- PTP clock state is the schedule time base; PHC availability and correctness directly affect TAS start times.
- QSYS scheduler and queue gate state interact with other qdisc offloads such as TBF, CBS, ETS, and MQPRIO through shared scheduler resources.

## Risks

- GCL entries are shared globally, so schedules on one port can fail because another port consumes entries.
- List state transitions are hardware-driven and can be overwritten by hardware; shutdown retries but does not return a timeout error when the final state is not explicitly checked after the loop.
- Base-time arithmetic mixes `ktime_t`, u64 remainders, and u32 cycle time; overflow and unit errors would shift schedules.
- Restoring all gates open after shutdown is essential. Missing that step can leave queues closed after deleting TAPRIO.
- Link-speed metadata must match actual port speed or guard-band calculations can be wrong.

## Test/Build Signals

- Build signal: TAPRIO offload structures and QSYS TAS register fields must compile with this driver.
- Functional tests should add, replace, and delete schedules with one and many entries, including pending-to-operating transitions.
- Boundary tests should cover invalid cycle extension, too many entries, sub-1-us intervals, greater-than-1-second intervals, cycle shorter than total intervals, and exhausted GCL entries.
- Runtime validation should compare gate states and traffic timing against PHC time, including schedule replacement while a previous schedule is operating.
