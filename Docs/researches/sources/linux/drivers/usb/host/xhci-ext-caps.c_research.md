# Research: sources/linux/drivers/usb/host/xhci-ext-caps.c

## Purpose

This file handles selected xHCI extended capabilities beyond generic discovery. Its main behavior is creating an auxiliary Intel USB role-switch platform device when an Intel vendor-specific xHCI capability is present and the controller quirk requests it.

## Important APIs and data structures

- `xhci_ext_cap_init()` is the exported entry point. It scans all extended capabilities and reacts to supported IDs.
- `xhci_create_intel_xhci_sw_pdev()` allocates and registers a platform device named `intel_xhci_usb_sw` for Intel role-switch support.
- `xhci_intel_unregister_pdev()` is a devm cleanup action used to unregister the auxiliary platform device automatically.
- `role_switch_props` provides the `sw_switch_disable` property for Cherryview xHCI devices.
- Constants define the platform-device name, resource size, and Cherryview PCI device ID.

## Control flow

`xhci_ext_cap_init()` starts at the xHCI capability base and calls `xhci_find_next_ext_cap(base, 0, 0)` to iterate all extended capabilities. For each capability, it reads the header and switches on `XHCI_EXT_CAPS_ID()`. When it sees `XHCI_EXT_CAPS_VENDOR_INTEL` and the xHCI instance has `XHCI_INTEL_USB_ROLE_SW`, it calls `xhci_create_intel_xhci_sw_pdev()`. That function allocates a platform device, creates a memory resource covering the capability window, adds a software node property for Cherryview, parents the platform device to the xHCI PCI device, registers it, and installs a devm unregister action.

## Dependencies

The file depends on platform device, device property, PCI, and xHCI core APIs. It uses `xhci_find_next_ext_cap()` and extended-capability IDs from `xhci-ext-caps.h` via `xhci.h`. It assumes the host controller device is a PCI device when creating the Intel role-switch child because it calls `to_pci_dev()`.

## Integration points

The exported `xhci_ext_cap_init()` is called from xHCI host initialization after capability registers are mapped and quirk flags are known. The created platform device is consumed by the Intel USB role-switch driver identified by `USB_SW_DRV_NAME`. Device-managed cleanup ties the child device lifetime to the xHCI parent.

## Risks

This code is intentionally narrow: it only handles Intel vendor capability ID 192. Calling `to_pci_dev()` assumes the quirk is only set for PCI-backed controllers. Resource address calculation uses `hcd->rsrc_start + cap_offset` and a fixed 0x400-byte window, so a bad capability offset or resource size could expose the wrong MMIO range. Returning errors from platform-device creation can fail xHCI extended-cap initialization.

## Test/build signals

Build should include PCI, platform-device, and property APIs. Runtime validation on an affected Intel controller should show an `intel_xhci_usb_sw` platform device with one MMIO resource; Cherryview should also expose the `sw_switch_disable` property. Controllers without the quirk or without the Intel vendor cap should return success without creating a child device.
