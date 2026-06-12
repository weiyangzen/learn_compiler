# Research: sources/linux/drivers/perf/starfive_starlink_pmu.c

## Purpose

This file implements the StarFive StarLink uncore PMU driver for the JH8100 StarLink interconnect. It exposes a fixed set of interconnect/cache events and a dedicated cycle counter through perf, with one selected CPU used for event context and interrupt affinity.

## Important APIs/Data Structures

- `struct starlink_pmu` wraps `struct pmu`, MMIO base, IRQ, CPU hotplug node, CPU PM notifier, per-CPU event storage, and exported cpumask.
- `struct starlink_hw_events` stores active `perf_event` pointers and a `used_mask` bitmap for 16 programmable counters plus the dedicated cycle counter index 63.
- Sysfs attributes define format `event=config:0-31`, event aliases, and the PMU cpumask.
- Register constants define event select, event counter, cycle counter, global enable, interrupt enable, and overflow status registers.

## Control Flow

- `starlink_pmu_init()` allocates a dynamic CPU hotplug state and registers the platform driver.
- `starlink_pmu_probe()` maps MMIO, allocates per-CPU event state, requests IRQ, adds CPU hotplug and CPU PM hooks, initializes the perf callback table, and registers the PMU.
- `starlink_pmu_event_init()` rejects sampling, per-task use, invalid groups, and negative CPUs, then pins the event to the selected cpumask CPU.
- Add/start programs a counter slot or dedicated cycle counter, seeds the counter to half range, writes event select for non-cycle events, enables interrupts, and enables the global PMU.
- The IRQ handler scans active counter slots, clears overflow bits, updates counts, and resets periods.

## Dependencies

- Perf core, platform device/OF matching, MMIO, IRQ, CPU hotplug, optional CPU PM notifier support, per-CPU allocation, and sysfs helpers.
- Device tree compatible `starfive,jh8100-starlink-pmu`.

## Integration Points

- Perf userspace sees PMU name `starfive_starlink_pmu` with event aliases such as `read_request`, `read_miss`, and `writeback`.
- CPU hotplug callbacks maintain PMU context on an online CPU and move IRQ affinity with context migration.
- CPU PM notifier stops and restarts active counters around low-power transitions.

## Risks

- The global enable register affects the whole block, so stop/start interactions among multiple events must preserve intended active counters.
- The cycle counter uses index 63 while programmable counters use 0-15; bitmap clearing and overflow scanning must keep that special case straight.
- As an uncore PMU, accepting per-task or sampling attribution would be misleading; the driver rejects these paths.
- Interrupt handling repeatedly reads overflow status while scanning event slots, so missed or reordered status updates would affect accounting.

## Test/Build Signals

- Build signal is successful compilation with OF, perf, IRQ, CPU hotplug, and optional CPU PM.
- Runtime signal is PMU registration plus `/sys/bus/event_source/devices/starfive_starlink_pmu`.
- Perf smoke tests can run `perf stat -a -e starfive_starlink_pmu/read_request/` and `cycles`.
- CPU hotplug and suspend/resume tests should confirm cpumask migration, IRQ affinity, and count continuity.
