# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/mipi-i3c-hci-pci.c

## Purpose
This file is PCI glue for the MIPI I3C HCI platform driver. It binds Intel PCI devices, maps the shared HCI BAR, creates one or more platform child instances through MFD cells, handles Intel-specific reset/LTR/debugfs setup, and coordinates parent-managed PM for children.

## Important APIs/Data Structures
`struct mipi_i3c_hci_pci` stores the PCI device, mapped base, instance metadata, and private host data. `struct mipi_i3c_hci_pci_info` describes instance names, IDs, offsets, counts, init/exit hooks, and whether parent PM controls child instances. `struct intel_host` stores private register base, cached LTR values, and debugfs root. Intel info tables describe multi-instance and single-instance layouts.

## Control Flow
Probe enables the PCI device, sets bus mastering, maps BAR0, allocates one IRQ vector, runs Intel init, adds MFD child platform devices with per-instance `base_regs`, stores driver data, and allows runtime PM. Suspend walks child devices in reverse order and calls `i3c_hci_rpm_suspend()` for operational MFD children; resume walks forward and calls `i3c_hci_rpm_resume()`. Removal runs vendor exit, forbids runtime PM, and removes MFD children.

## Dependencies
The file depends on PCI, MFD, platform data `mipi-i3c-hci.h`, PM QoS, debugfs, runtime PM, and exported HCI runtime PM helpers from `core.c`.

## Integration Points
The MFD cells instantiate platform devices named `intel-lpss-i3c`, which match `core.c` platform IDs and inherit parent-managed RPM quirks. Child platform data provides register bases for each HCI instance inside the shared PCI BAR.

## Risks
Instance tracking assumes at most two instances despite comments noting hardware may allow more. Parent-managed suspend/resume depends on reading child `HC_CONTROL` state and replaying only operational children. LTR programming is Intel-specific and exposed through PM QoS callbacks; incorrect values affect power/performance behavior.

## Test/Build Signals
Build coverage requires PCI, MFD, PM, debugfs, and HCI platform data headers. Runtime signals include successful binding to listed Intel PCI IDs, creation of expected child platform devices, debugfs LTR files, and suspend/resume sequences that preserve child HCI operation.
