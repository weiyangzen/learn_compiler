# Research: sources/linux/drivers/dma/idxd/perfmon.c

## Purpose
This file exposes IDXD hardware performance counters as a Linux `perf` PMU. It validates perf events, assigns hardware counters, programs event and filter registers, handles counter overflow interrupts, and registers or unregisters the PMU instance per device.

## Important APIs/Data Structures
- `perfmon_pmu_init()` probes perfmon capability registers and registers the PMU.
- `perfmon_pmu_remove()` unregisters the PMU and frees the per-device `struct idxd_pmu`.
- `perfmon_pmu_event_init()`, `perfmon_pmu_event_add()`, `perfmon_pmu_event_start()`, `perfmon_pmu_event_stop()`, and `perfmon_pmu_event_del()` provide the `struct pmu` method table.
- `perfmon_counter_overflow()` is the interrupt-side overflow service routine called from `irq.c`.
- `struct idxd_pmu` is the central state holder: PMU name, counter count and width, supported filters/categories, `event_list`, and `used_mask`.
- `event->attr.config` and `config1` are decoded through `union event_cfg` and `union filter_cfg` from `registers.h`.
- Sysfs format attributes are built with `DEFINE_PERFMON_FORMAT_ATTR(...)` from `perfmon.h`.

## Control Flow
- `perfmon_pmu_init()` first rejects devices with no perfmon table offset, then allocates `idxd_pmu`, resets perfmon hardware, reads `PERFCAP`, and validates that counters, width, overflow interrupt support, freeze support, and event categories exist.
- After capability parsing it records supported filters and counts, initializes the PMU method table through `idxd_pmu_init()`, and registers the PMU with `perf_pmu_register()`.
- `perfmon_pmu_event_init()` validates perf type, rejects sampling and invalid CPU placement, binds the event to this device PMU, snapshots the perfmon table base, and validates grouped events with `perfmon_validate_group()`.
- `perfmon_pmu_event_add()` collects events, allocates a free counter bit, snapshots the current hardware config through `perfmon_assign_hw_event()`, and optionally starts the event immediately.
- `perfmon_pmu_event_start()` decodes category/event/filter fields from user-supplied attrs, writes supported filters into `FLTCFG`, snapshots the current counter value into `prev_count`, and writes the enable and overflow-interrupt bits to `CNTRCFG`.
- `perfmon_pmu_event_stop()` removes the event from `event_list`, clears the counter enable bit, optionally updates software-visible counts, and releases the counter bit in `used_mask`.
- `perfmon_counter_overflow()` reads `OVFSTATUS`, updates any overflowing event counts, and writes back per-bit clear values until no overflow bits remain or a failsafe loop limit is hit.

## Dependencies
- Uses register address macros and capability unions from `perfmon.h` and `registers.h`.
- Depends on `idxd.h` for `struct idxd_device`, `struct idxd_pmu`, and device type identification (`IDXD_TYPE_DSA` vs `IDXD_TYPE_IAX`).
- Uses the Linux perf subsystem (`struct perf_event`, `struct pmu`, group iteration helpers, `perf_pmu_register()`).
- Overflow service depends on `irq.c` to dispatch `IDXD_INTC_PERFMON_OVFL`.

## Integration Points
- The PMU is device-scoped and named `dsa%d` or `iax%d`, so userspace perf tooling sees one PMU instance per IDXD device.
- The `format` sysfs group defines how userspace encodes event category, event ID, and optional WQ/TC/page-size/transfer-size/engine filters.
- `perfmon_counter_overflow()` is invoked from the IDXD misc IRQ path, so PMU correctness depends on device interrupt enablement elsewhere in the driver.
- Filter visibility is pruned dynamically by `idxd_pmu_init()` so unsupported hardware filters do not appear in the PMU format directory.

## Risks
- Group validation uses a fake PMU object and software-only counter assignment; if hardware scheduling constraints ever become more complex than simple slot counting, this validation would become too weak.
- Counter stop removes an event from `event_list` by compaction; misuse of `n_events` or stale indices would misroute overflow updates.
- Overflow handling assumes bounded re-overflow while servicing. The `WARN_ON_ONCE(ovfstatus)` path documents a theoretical failure if counters wrap twice during servicing.
- `skip_filter()` mutates the shared sysfs attribute pointer array in place; it is fine for one-time setup but not designed for repeated heterogeneous PMU reconfiguration.

## Test/Build Signals
- Build signals are the PMU callbacks and exported `perfmon_pmu_init/remove` plus `perfmon_counter_overflow`.
- Runtime success signals include a registered PMU visible to perf tooling and functioning `format` attributes corresponding to supported filters.
- Runtime failures are mainly silent rejections (`-ENODEV`, `-EINVAL`, `-ENOMEM`) during PMU registration or event setup, plus a kernel warning if overflow bits cannot be cleared cleanly.
