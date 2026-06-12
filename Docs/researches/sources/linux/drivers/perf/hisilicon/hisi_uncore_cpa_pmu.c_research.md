# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_cpa_pmu.c

## Purpose
`hisi_uncore_cpa_pmu.c` provides the HiSilicon Coherency Protocol Agent uncore PMU driver. It supplies CPA-specific register operations, event aliases, topology naming, and power-management handling to the shared HiSilicon uncore PMU framework.

## Important APIs/data structures
- CPA register constants cover performance control, event control, interrupt mask/status/clear, event type registers, version, counter registers, and a CPA configuration power-management bit.
- `hisi_uncore_cpa_pmu_ops` implements the shared `struct hisi_uncore_ops` callbacks for event type programming, counter start/stop, counter enable/disable, interrupt mask/status/clear, and counter read/write.
- CPA has eight 64-bit counters and accepts 8-bit event IDs up to `0xff`.
- Sysfs exposes `event` format plus CPA event aliases such as cycles and P0/P1 read/write data.

## Control flow
Probe allocates `struct hisi_pmu`, initializes topology, requires `sicl_id` and `index_id`, maps MMIO, reads the version, initializes IRQ through the shared helper, fills counter metadata and operations, creates a `hisi_sicl<id>_cpa<idx>` PMU name, initializes the common PMU, disables CPA power management for PMU use, registers CPU hotplug, and registers perf. Remove unregisters perf, removes hotplug, and re-enables CPA power management.

## Dependencies
The driver depends on ACPI ID `HISI0281`, platform MMIO resources, the shared `hisi_uncore_pmu` framework and exported `HISI_PMU` namespace, CPU hotplug, IRQ helpers, and perf core.

## Integration points
The shared HiSilicon uncore code owns generic perf event lifecycle, IRQ handling, CPU migration, event validation, and common cpumask/identifier sysfs groups. This file plugs CPA hardware operations and event tables into that framework.

## Risks
- CPA power management is disabled while the PMU is active; failure paths must re-enable it to avoid leaving the block in the wrong power state.
- Event type packing writes four 8-bit event codes per register; wrong shifts can corrupt adjacent counters.
- Topology properties are mandatory for PMU naming and registration.
- The driver assumes 64-bit counter registers at fixed 8-byte spacing.

## Test/build signals
Build requires `CONFIG_HISI_PMU`, ARM64 ACPI, and the shared uncore PMU object. Runtime signals include ACPI enumeration of `HISI0281`, a `hisi_sicl*_cpa*` PMU, visible CPA event aliases and identifier, working overflow interrupts through the shared ISR, and CPA power-management restoration on remove or failed registration.
