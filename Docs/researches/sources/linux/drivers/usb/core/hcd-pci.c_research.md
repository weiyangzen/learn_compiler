# Research: sources/linux/drivers/usb/core/hcd-pci.c

## Purpose
This file is the generic PCI bus glue for USB host controller drivers. It allocates PCI resources, creates and registers `struct usb_hcd` instances, coordinates EHCI companion-controller handoff, removes controllers, handles shutdown, and provides common PCI PM callbacks for HCD drivers.

## Important APIs and Data Structures
The exported probe/remove/shutdown APIs are `usb_hcd_pci_probe()`, `usb_hcd_pci_remove()`, and `usb_hcd_pci_shutdown()`. `usb_hcd_pci_pm_ops` exports the shared PCI power-management operation table. Companion coordination is serialized by `companions_rwsem`; helper callbacks include `ehci_pre_add()`, `ehci_post_add()`, `non_ehci_add()`, `ehci_remove()`, and, under PM, `ehci_wait_for_companions()`.

The code works with `struct pci_dev`, `struct usb_hcd`, and HCD-driver flags such as `HCD_MEMORY` and the `HCD_MASK` speed classification. It uses HCD driver callbacks including `pci_suspend`, `pci_resume`, `pci_poweroff_late`, `shutdown`, and the generic `usb_add_hcd()` / `usb_remove_hcd()` lifecycle from `hcd.c`.

## Control Flow
`usb_hcd_pci_probe()` rejects disabled USB or missing drivers, enables the PCI device, allocates an interrupt vector for non-xHCI HCDs, creates an HCD with `usb_create_hcd()`, records AMD resume quirks, maps memory BARs for memory-mapped controllers or claims I/O BARs for UHCI-style controllers, and sets bus mastering. For EHCI, it takes the companion write lock, stores driver data, unconfigures OHCI/UHCI companion root hubs before adding EHCI, calls `usb_add_hcd()`, then reconfigures companions and stores high-speed companion pointers. For non-EHCI, it adds the HCD under the read lock and records any EHCI high-speed companion. On success it enables controller wakeup and may drop a runtime-PM reference for run-wake devices; failures unwind HCD, IRQ vectors, and PCI enablement.

`usb_hcd_pci_remove()` retrieves the HCD, balances run-wake runtime PM, fakes an IRQ so the HCD can notice removed hardware, clears companion pointers under the companion semaphore, calls `usb_remove_hcd()`, clears driver data, drops the HCD reference, frees non-xHCI IRQ vectors, and disables the PCI device. Shutdown invokes the HCD shutdown callback when hardware is accessible, frees the primary IRQ if needed, and disables PCI.

PM paths require root hubs to be suspended before controller PCI suspend. `suspend_common()` checks wakeup policy, rejects suspend on pending root-hub wakeups, calls the HCD's `pci_suspend()`, synchronizes the interrupt when appropriate, and disables the PCI device. `resume_common()` re-enables PCI, restores bus mastering, makes EHCI wait for companions during system resume, calls `pci_resume()`, and marks the HC dead on resume failure. Sleep noirq callbacks save PCI state and enter low power through `pci_prepare_to_sleep()`, with PowerMac ASIC clock hooks where configured. Runtime suspend/resume wraps the same common logic.

## Dependencies
The implementation depends on the PCI core, IRQ vector allocation, PCI resource management, runtime and system PM, USB HCD core APIs from `hcd.c`, USB configuration calls for companion root hubs, EHCI/OHCI/UHCI PCI class codes, optional PowerMac platform hooks, and HCD driver callbacks supplied by concrete host-controller drivers.

## Integration Points
PCI HCD drivers place these helpers in their `struct pci_driver` probe, remove, shutdown, and PM slots. `usb_hcd_pci_probe()` is the bridge from PCI enumeration into `usb_create_hcd()` and `usb_add_hcd()`. EHCI companion handling updates `usb_bus.hs_companion`, which `driver.c` later consults during resume ordering for full/low-speed devices. PM callbacks coordinate with root-hub suspend from `generic.c` and HCD bus state from `hcd.c`.

## Risks
EHCI companion handoff is ordering-sensitive: companions are temporarily unconfigured and locked while EHCI is added, and failure paths must reconfigure and unlock them. xHCI manages interrupts differently, so generic IRQ allocation is intentionally skipped for USB3-class HCDs. Suspend can race with root-hub wakeup and must resume the controller if wakeup appears during `pci_suspend()`. Remove can occur without electrically present hardware, so paths avoid assuming MMIO is valid and fake an IRQ before teardown. Runtime-PM reference balancing for run-wake devices must match probe and remove.

## Test and Build Signals
Build coverage requires PCI and USB HCD support, plus `CONFIG_PM` for PM operations. Runtime signals include successful PCI probe logs, resource mapping or I/O-region claiming, IRQ assignment for non-xHCI controllers, root-hub registration through `usb_add_hcd()`, correct EHCI/OHCI/UHCI companion pointers and reconfiguration, clean remove after physical eject or module unload, shutdown callback invocation, and suspend/resume tests covering pending wakeups, EHCI companion ordering, and runtime suspend/resume.
