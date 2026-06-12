# Research: sources/linux/drivers/usb/host/xhci-pci.c

## Purpose

`xhci-pci.c` is the generic PCI bus glue for Linux xHCI controllers. It binds PCI xHCI class devices, applies vendor/device quirks, manages MSI/MSI-X/legacy interrupts, creates USB2 and USB3 root hubs, and connects PCI PM callbacks to the xHCI core.

## Important APIs/Data Structures

- `xhci_pci_hc_driver` is initialized with `xhci_init_driver()` and PCI-specific overrides.
- `xhci_pci_common_probe()` is the shared probe used by the generic PCI driver and Renesas firmware wrapper.
- `xhci_pci_remove()` is exported for shared remove handling.
- `xhci_pci_quirks()` maps PCI vendor/device/revision IDs to `xhci->quirks` bits.
- `xhci_try_enable_msi()`, `xhci_msix_sync_irqs()`, and `xhci_cleanup_msix()` manage interrupt mode selection and cleanup.
- `xhci_pci_suspend()`, `xhci_pci_resume()`, `xhci_pci_poweroff_late()`, and `xhci_pci_shutdown()` implement PCI PM and shutdown-specific workarounds.
- `xhci_pci_update_hub_device()` adds ACPI USB3 port LPM incapability handling before generic hub update.

## Control Flow

Module init creates the HCD driver with PCI overrides and registers a PCI driver for xHCI class devices. Probe optionally defers Renesas devices to `xhci-pci-renesas`, obtains/reset optional reset control, prevents runtime suspend during two-root-hub setup, calls `usb_hcd_pci_probe()` for the USB2 root hub, creates/registers a shared USB3 HCD when needed, initializes xHCI extended capabilities, enables streams when supported, configures runtime PM policy, and sets DMA segment size. Start-time code enables MSI/MSI-X with legacy fallback before `xhci_run()`. Suspend applies quirk-specific register changes then calls `xhci_suspend()`. Resume restores resets/Intel port routing/quirk state and calls `xhci_resume()`.

## Dependencies

The file depends on PCI, PM runtime, ACPI, reset controls, USB HCD PCI helpers, and generic xHCI core APIs from `xhci.h` and trace helpers. It also calls platform quirk helpers such as AMD PLL checks and Intel port routing helpers provided elsewhere in the USB host subsystem.

## Integration Points

It exports `xhci_pci_common_probe()` and `xhci_pci_remove()` in namespace `xhci` for the Renesas PCI wrapper. It is the default driver for PCI class `PCI_CLASS_SERIAL_USB_XHCI`. Its quirk bits are consumed throughout the xHCI core, including ring handling, hub logic, memory setup, suspend/resume, and endpoint scheduling.

## Risks

The quirk table is broad and vendor-specific; missing or overbroad IDs can cause regressions in MSI, streams, LPM, suspend, or reset behavior. Interrupt fallback must keep IRQ ownership and vector cleanup correct. Runtime PM is carefully staged around dual roothub initialization. Suspend/resume paths alter vendor registers and reset controls, so ordering matters for wake and D3 behavior.

## Test/Build Signals

Build with PCI xHCI support validates exported symbols and PM hooks. Runtime signals include successful interrupt allocation, both USB2/USB3 root hubs appearing, correct stream enablement, no IRQ leaks on remove, and suspend/resume across representative Intel, AMD, Renesas, ASMedia, VIA, Fresco, and other quirked controllers.
