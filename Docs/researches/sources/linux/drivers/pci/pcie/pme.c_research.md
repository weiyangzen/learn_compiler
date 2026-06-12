# Research: sources/linux/drivers/pci/pcie/pme.c

## Purpose

`pme.c` implements native PCIe Power Management Event service support. It handles PME interrupts from Root Ports and Root Complex Event Collectors, identifies the device that requested wake/resume, marks devices as wake-capable, and manages suspend/resume interrupt behavior including wake IRQ use.

## Important APIs/Data Structures

The external helper `pcie_pme_interrupt_enable()` toggles PME interrupt generation in Root Control. `pcie_pme_msi_disabled` and `pcie_pme_disable_msi()` integrate with the port driver to avoid MSI for PME on selected systems or with the `pcie_pme=nomsi` boot option.

`struct pcie_pme_service_data` stores a spinlock, service device pointer, work item, and `noirq` state. The service driver is `pcie_pme_driver` for `PCIE_PORT_SERVICE_PME`.

## Control Flow

Probe accepts Root Ports and RCECs, allocates service data, disables PME interrupts, clears root PME status, requests the IRQ, marks the port and downstream/RCEC-associated devices wake-capable, then enables PME interrupts.

The IRQ handler reads Root Status, filters for PME, disables PME interrupts under lock, and schedules non-freezable work. The work function loops while PME is pending: it reads Root Status, clears PME status, extracts Requester ID, drops the lock to handle the request, and rechecks until no pending bit remains or interrupts are disabled. It re-enables PME interrupts before exiting.

Request handling checks whether the PME came from the port itself, a device on the reported bus/devfn, or a PCIe-to-PCI bridge converting downstream PME. When a source is found and its PME status is set, it records a wakeup event and requests runtime resume.

Suspend uses IRQ wake when the port or downstream devices may wake the system; otherwise it disables PME interrupts and synchronizes the IRQ. Resume either reenables disabled interrupts or disables IRQ wake.

## Dependencies

The file depends on PCIe Root Control/Status helpers, PCI PME status helpers, runtime PM, wakeup events, PCI bus walking with `pci_bus_sem`, IRQ handling, and RCEC walking.

## Integration Points

`portdrv.c` creates PME service devices and may force INTx fallback when `pcie_pme_no_msi()` is true. The PME service exposes wake capability to child devices and bridges PCIe in-band PME messages into normal PCI runtime PM resume requests.

## Risks

Requester IDs can point to the port, a missing device, or a bridge that converted conventional PCI PME. Misidentification leads to spurious interrupt logs or missed wakeups. Workqueue handling must avoid re-enabling interrupts while `noirq` is set. MSI PME signaling has platform quirks, so boot/DMI disabling must remain honored.

## Test/Build Signals

Build signal is `CONFIG_PCIE_PME` with PM enabled. Runtime signals include `Signaling with IRQ` probe logs, successful wake-capable marking, runtime resume requests after PME, no repeated spurious interrupt floods, correct behavior with `pcie_pme=nomsi`, and suspend paths using `enable_irq_wake()` when wake-capable descendants exist.
