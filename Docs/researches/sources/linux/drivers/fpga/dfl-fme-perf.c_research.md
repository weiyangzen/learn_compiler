# Research: sources/linux/drivers/fpga/dfl-fme-perf.c

## Purpose
- Implements perf PMU support for DFL FME global performance counters.
- Exposes clock, cache, fabric, VT-d, and VT-d SIP hardware counters as uncore-style perf events.

## Important APIs/Data Structures
- `struct fme_perf_priv` stores the MMIO base, PMU, feature ID, fabric-mode state, CPU binding, and CPU hotplug node/state.
- `struct fme_perf_event_ops` abstracts event validation, destroy, and counter-read callbacks per event type.
- Event config fields encode event ID, event type, and port ID in `perf_event_attr.config`.
- Attribute groups publish PMU format, cpumask, and dynamic events lists.

## Control Flow
- Feature init allocates private state, records the active CPU, registers CPU hotplug state/instance, registers the PMU, and stores private data on the feature.
- PMU registration initializes fabric mode, sets PMU callbacks, capabilities, and a device-specific PMU name such as `dfl_fme0`.
- Event init rejects sampling, per-task, wrong-CPU, invalid type, invalid event, and unsupported port modes, then records event fields in `hw_perf_event`.
- Start snapshots the current counter; read/stop calculate deltas from hardware counters; destroy releases fabric-mode user accounting when needed.
- CPU hotplug migrates the PMU context when the bound CPU goes offline.
- Feature uninit unregisters the PMU and removes hotplug registration.

## Dependencies
- Depends on Linux perf events, CPU hotplug, DFL feature IDs, MMIO accessors, atomic polling, bitfield helpers, and FME register definitions.
- Requires `PERF_EVENTS` through `FPGA_DFL_FME` Kconfig.

## Integration Points
- Registered as an FME subfeature for `FME_FEATURE_ID_GLOBAL_IPERF` and `FME_FEATURE_ID_GLOBAL_DPERF`.
- Userspace tools such as `perf stat` discover events under the PMU device and use `event`, `evtype`, and `portid` format fields.

## Risks
- Fabric counters have a shared global mode; simultaneous root and per-port users are rejected to avoid conflicting hardware programming.
- Counter reads program selector registers before reading counters, so polling for matching event code is required and can timeout.
- 64-bit counters may be split into 32-bit reads; `fme_read_perf_cntr_reg()` uses extra reads to avoid carry races.
- PMU is CPU-bound and rejects events on other CPUs, so CPU hotplug migration must keep contexts valid.

## Test/Build Signals
- Build signal is successful linkage into `dfl-fme.o` with perf support.
- Runtime checks include PMU device creation, cpumask visibility, event-list visibility differences between IPERF and DPERF, `perf stat` on valid events, rejection of sampling/per-task events, and CPU hotplug migration.
