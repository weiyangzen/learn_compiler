# Research: sources/linux/drivers/usb/dwc3/dwc3-pci.c

## Purpose
`dwc3-pci.c` is the PCI glue driver for DWC3 controllers, primarily Intel and AMD SoCs. It converts a PCI function into a child `dwc3` platform device, supplies platform resources and software-node properties, applies board/SoC quirks, and handles ACPI DSM power transitions.

## Important APIs/data structures
`struct dwc3_pci` stores the child platform device, PCI device, ACPI DSM GUID, DSM power flag, and async wakeup work. Software-node property tables describe Intel, Intel charger-detect, Bay Trail, Merrifield, AMD NL, and AMD MR behavior. `dwc3_pci_quirks()` handles Intel BXT DSM setup, Bay Trail ULPI refclock/GPIO quirks, predictable child naming, and charger-detect selection. `dwc3_pci_dsm()` evaluates ACPI `_DSM` for D0/D3.

## Control flow
Probe enables the PCI device, sets bus mastering, allocates a child `dwc3` platform device, maps PCI BAR0 and IRQ into platform resources, links ACPI companion/parent, applies software-node quirks from the PCI ID table, registers the child, enables wakeup, stores driver data, and initializes resume work. Remove cancels work, removes Bay Trail GPIO lookup fallback, disables wakeup, removes the software node, and unregisters the child. Runtime/system PM evaluate ACPI DSMs where required; runtime resume also queues work to runtime-resume the child.

## Dependencies
Depends on PCI, platform devices, ACPI, DMI, GPIO descriptors and lookup tables, runtime/system PM, workqueues, and DWC3 core property consumption.

## Integration points
The PCI ID table covers many Intel generations plus AMD devices, each pointing to a software node consumed by the child DWC3 platform driver. ACPI companion sharing lets the child inherit firmware context. Bay Trail GPIO mappings coordinate with a ULPI PHY device named `dwc3.ulpi`.

## Risks
Board quirks rely on DMI/ACPI heuristics and fallback GPIO numbering. Software-node properties are behavioral contracts for the child; wrong selection changes role mode, extcon name, reserved endpoints, and hardware quirks. Runtime suspend returns `-EBUSY` when wakeup is disabled, which affects autosuspend expectations. ACPI DSM failures block PM transitions on flagged Intel devices.

## Test/build signals
Build coverage needs PCI, ACPI, GPIO, PM, and platform-device support. Runtime signals include child platform device registration with BAR/IRQ resources, correct software-node properties by PCI ID, Bay Trail ULPI refclock enable and GPIO toggling, ACPI DSM calls on BXT/BXT-M/EHL, and successful runtime resume of the child after PCI wake.
