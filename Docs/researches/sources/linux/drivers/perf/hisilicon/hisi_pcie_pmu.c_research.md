# Research: sources/linux/drivers/perf/hisilicon/hisi_pcie_pmu.c

## Purpose
`hisi_pcie_pmu.c` implements the HiSilicon PCIe PMU driver for Huawei RCiEP devices. It exposes bandwidth, latency, packet count, timing, threshold, trigger, Root Port, and requester BDF filters through perf, and manages eight hardware counter pairs with MSI overflow interrupts.

## Important APIs/data structures
- `struct hisi_pcie_pmu` stores the perf PMU, PCI device, BAR base, IRQ, identifier, BDF range, owner CPU, hotplug node, and active events for eight counters.
- Event format fields include `event` in `config`, threshold/trigger/length mode in `config1`, and port/BDF target filters in `config2`.
- The event ID uses bit 16 to select the extension counter register for count/time companion events while bits 0-15 program the real hardware event.
- Register helpers read/write global control, event control, normal counters, extension counters, interrupt status/mask, BDF range, version, and instance info.
- Perf callbacks are implemented directly rather than through `hisi_uncore_pmu`.

## Control flow
PCI probe enables the device, maps BAR 2, reads BDF and instance info, builds a `hisi_pcie<sicl>_core<core>` PMU name, allocates an MSI vector, registers CPU hotplug, and registers the perf PMU. Event init selects normal or extension counter base, rejects sampling/task events, validates threshold and trigger lengths, and requires either a port filter or a BDF that resolves to a Root Port in the PMU's advertised BDF range. Group validation counts unique hardware configurations so related latency/count companion events can share a counter. Add either reuses a related event's counter or resets an idle counter. Start programs event control, enables counter and interrupt, initializes the period to `BIT_ULL(63)`, and reloads if requested. IRQ scans all counters, clears interrupt status, updates affected events, and resets periods.

## Dependencies
The driver depends on PCI device binding, MSI vectors, BAR mapping, PCI Root Port lookup, perf core, IRQ APIs, CPU hotplug, NUMA-local CPU selection, and Huawei PCI device ID `0xa12d`.

## Integration points
It registers as a `pci_driver` named `hisi_pcie_pmu`. Sysfs exposes event aliases, format fields, bus/BDF range, cpumask, and hardware identifier. CPU hotplug migrates perf contexts and IRQ affinity to a local online CPU.

## Risks
- Related events share counters only when grouped with matching filter configuration; deleting one event clears the shared slot unconditionally, so grouping assumptions are important.
- BDF validation takes PCI references and depends on `pcie_find_root_port` returning a root within the advertised BDF range.
- Unsupported event counters may be unwritable; `hisi_pcie_pmu_set_period` detects unchanged counters but wrong handling could corrupt counts.
- Threshold/trigger maximums are enforced in software and must track hardware encoding limits.

## Test/build signals
Build requires `CONFIG_HISI_PCIE_PMU`, PCI, ARM64, perf, and MSI support. Runtime signals include binding to PCI vendor Huawei device `0xa12d`, visible `hisi_pcie*_core*` PMUs, valid `bus/bdf_min/bdf_max` sysfs values, rejection of invalid BDF filters, shared-counter grouped latency/count events, overflow MSI updates, and CPU hotplug migration.
