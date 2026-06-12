# Research: sources/linux/drivers/perf/cxl_pmu.c

## Purpose
`cxl_pmu.c` implements the perf PMU driver for CXL 3.x Component PMU devices. It discovers CXL PMU capabilities from the device's standard register block, exposes only hardware-supported events and filters through sysfs, registers a per-device perf PMU, and maintains counter state across perf add/start/stop/read and MSI overflow interrupts.

## Important APIs/data structures
- `struct cxl_pmu_info` owns the perf `struct pmu`, MMIO base, counter bitmaps, event capability lists, per-counter `perf_event` pointers, IRQ, CPU hotplug node, and HDM filter support.
- `struct cxl_pmu_ev_cap` records vendor ID, group ID, supported event mask, and either fixed counter index or configurable event capability index.
- Register definitions cover `CXL_PMU_CAP_REG`, event capability registers, counter config registers, filter config registers, counter registers, freeze, and overflow status.
- Sysfs format fields map `mask/gid/vid` to `config`, threshold/edge/invert/hdm filter enable to `config1`, and HDM decoder to `config2`.
- Perf callbacks are `cxl_pmu_event_init`, `cxl_pmu_event_add`, `cxl_pmu_event_del`, `cxl_pmu_event_start`, `cxl_pmu_event_stop`, `cxl_pmu_read`, `cxl_pmu_enable`, and `cxl_pmu_disable`.

## Control flow
Probe allocates `cxl_pmu_info`, reads the PMU capability register, requires counters to be writable while frozen, builds separate lists for fixed-function and configurable event capabilities, allocates the event pointer array, requests the CXL PMU MSI vector, registers a CPU hotplug instance, and registers the perf PMU. Event initialization rejects sampling and task-bound events, validates that the requested VID/GID/mask matches either a fixed counter exactly or a configurable capability as a subset, and pins the event to the current PMU CPU. Add allocates a fixed or configurable counter, records the selected event capability index in `hw.event_base`, and may start immediately. Start programs HDM filtering, counter config, threshold, event mask, interrupt-on-overflow, and counter value. IRQ handling reads the overflow register, updates affected active events with overflow-aware delta accounting, and clears overflow bits.

## Dependencies
This file depends on the Linux perf core, CPU hotplug, PCI MSI/vector helpers, CXL bus driver registration, CXL PMU device objects from `../cxl/pmu.h`, CXL device IDs and module aliasing, and 64-bit MMIO access helpers. It imports the `CXL` namespace.

## Integration points
The driver binds as a `struct cxl_driver` for `CXL_DEVICE_PMU`. It names memory-device PMUs as `cxl_pmu_mem<assoc_id>.<index>`, exposes `events`, `format`, and `cpumask` sysfs groups, migrates perf contexts when its CPU goes offline, and steers the PMU IRQ affinity to the chosen CPU.

## Risks
- Capability parsing is central: incorrect interpretation of fixed-function event capability ownership can expose unsupported events or allocate counters incorrectly.
- The driver currently implements only HDM filtering, so future CXL filters need careful ABI extension across `config1/config2`.
- Overflow accounting depends on `counter_width`; bad hardware reporting can corrupt deltas.
- Probe rejects devices without interrupt capability, so polling-only CXL PMUs are unsupported here.
- The freeze/unfreeze behavior assumes the hardware honors writable-while-frozen and freeze capability bits.

## Test/build signals
Build coverage requires CXL PMU support and perf enabled in a CXL-capable kernel configuration. Runtime signals include a `cxl_pmu_mem*` PMU under `/sys/bus/event_source/devices`, visible event files only for supported capabilities, successful `perf stat -e cxl_pmu_mem*/.../`, MSI overflow interrupts updating counts, and correct CPU migration after CPU offline events.
