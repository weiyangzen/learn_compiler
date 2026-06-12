# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_ddrc_pmu.c

## Purpose
`hisi_uncore_ddrc_pmu.c` implements HiSilicon DDR controller uncore PMU support across three hardware register layouts. It maps DDRC events to fixed or programmable counters, selects the correct register table from ACPI match data, and plugs DDRC operations into the shared HiSilicon uncore PMU framework.

## Important APIs/data structures
- `struct hisi_ddrc_pmu_regs` abstracts event counter, event control, event type, perf control, and interrupt registers for v1/v2/v3 hardware.
- `hisi_pmu_dev_info` instances select counter width, valid event range, sysfs attribute groups, and private register tables.
- V1 uses fixed-purpose 32-bit event counters at distinct offsets; v2/v3 use programmable 48-bit counters with regular counter/type register spacing.
- `hisi_uncore_ddrc_ops` supplies read/write counter, write event type, event index allocation, counter control, interrupt control, and status clear operations.

## Control flow
Probe allocates `struct hisi_pmu`, initializes topology, requires a `hisilicon,ch-id` channel and SCCL ID, loads ACPI match data, maps MMIO, reads the version, and for newer hardware requires `sub_id`. It initializes IRQs, copies device metadata, registers CPU hotplug, initializes the common PMU, and registers a PMU name that includes SCCL/channel and optionally sub-ID. Event allocation dispatches to the v1 fixed counter allocator when event type registers are unimplemented; otherwise it uses the common allocator.

## Dependencies
The driver depends on ACPI IDs `HISI0233`, `HISI0234`, and `HISI0235`, platform MMIO, device properties for topology/channel IDs, shared `hisi_uncore_pmu` APIs, CPU hotplug, IRQ support, and perf.

## Integration points
The shared uncore framework handles generic perf lifecycle, cpumask and identifier sysfs groups, interrupt dispatch, and CPU migration. DDRC event aliases differ by generation: v1 exposes flux/precharge/activate/rank-change events while v2/v3 expose cycles and flux read/write events.

## Risks
- V1 event IDs are used as counter indexes; event table or mask changes can break fixed-counter allocation.
- V2 and V3 differ only in interrupt register offsets, so match-data errors would produce silent interrupt failures.
- Newer hardware naming requires `sub_id`; missing firmware properties prevent probe.
- Counter width differs by generation, affecting overflow accounting in the shared helper.

## Test/build signals
Build requires `CONFIG_HISI_PMU` and the shared uncore PMU module. Runtime signals include ACPI enumeration for each supported ID, PMU names `hisi_sccl*_ddrc*` or `hisi_sccl*_ddrc*_*`, correct generation-specific event aliases, working fixed-counter conflict rejection on v1, and overflow interrupts using the expected register offsets for v2/v3.
