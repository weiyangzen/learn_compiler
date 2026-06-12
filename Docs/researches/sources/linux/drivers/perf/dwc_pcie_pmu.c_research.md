# Research: sources/linux/drivers/perf/dwc_pcie_pmu.c

## Purpose
`dwc_pcie_pmu.c` implements a perf PMU for Synopsys DesignWare PCIe Root Port RAS DES performance counters. It discovers Root Ports with a supported vendor-specific extended capability, creates platform PMU instances for them, and exposes time-based and lane-based PCIe events to perf.

## Important APIs/data structures
- `struct dwc_pcie_pmu` stores the perf PMU, Root Port `pci_dev`, RAS DES VSEC offset, link lane count, lane event bitmap, optional active time-based event, hotplug node, and owner CPU.
- `struct dwc_pcie_dev_info` links PCI devices to synthetic `platform_device` PMU instances for add/remove notification.
- `enum dwc_pcie_event_type` distinguishes `DWC_PCIE_TIME_BASE_EVENT` from `DWC_PCIE_LANE_EVENT`.
- Event ABI fields are `eventid`, `type`, and `lane` in `config`.
- Register helpers program `DWC_PCIE_EVENT_CNT_CTL`, `DWC_PCIE_EVENT_CNT_DATA`, and the time-based analysis control/data registers through PCI config space.

## Control flow
Module init scans existing PCI devices for a matching DWC RAS DES VSEC, registers platform devices, installs a CPU hotplug multi-state, registers the platform driver, and subscribes to PCI bus notifications for future hotplug. Platform probe maps the platform ID back to a PCI SBDF, validates the VSEC revision, derives the lane count, builds a PMU name, adds the CPU hotplug instance, and registers perf callbacks. Event init rejects sampling, task events, invalid lanes, nonmatching groups, and groups needing more than one time-based event or duplicate lane event. Add reserves either the single time-based slot or a lane-event bitmap bit and programs initial registers. Start/stop enable or disable the selected hardware path, and read/update either snapshots the 64-bit time-based counter or reads and clears the per-lane 32-bit counter.

## Dependencies
The driver depends on PCI, PCIe Root Port capability helpers, DesignWare RAS DES VSEC ID data from `<linux/pcie-dwc.h>`, platform devices, perf core, CPU hotplug, and PCI bus notifier infrastructure.

## Integration points
PMUs are named `dwc_rootport_<sbdf>` and expose `events`, `format`, and `cpumask` sysfs groups. The PCI bus notifier registers and unregisters platform PMU instances as Root Ports appear and disappear. CPU offline callbacks migrate perf contexts but no IRQ affinity is needed because this PMU does not use interrupts.

## Risks
- PCI config-space programming is shared by all users of the Root Port; event grouping protects the limited hardware slots but depends on correct event equivalence checks.
- Lane events are read-and-clear 32-bit counters, so long intervals or concurrent reads can lose counts.
- The platform-device indirection must stay synchronized with PCI hotplug; stale `pci_dev` references or duplicate registration would break probe/remove behavior.
- Only groups 6 and 7 are accepted for lane events; event table additions must respect that encoding.

## Test/build signals
Build requires the DesignWare PCIe PMU driver, PCI, and perf support. Runtime validation includes detection logs for the RAS DES VSEC, `dwc_rootport_*` event-source devices, correct lane count rejection for out-of-range lane filters, successful `perf stat` for one time-based event plus compatible lane events, and clean add/remove behavior during PCI hotplug.
