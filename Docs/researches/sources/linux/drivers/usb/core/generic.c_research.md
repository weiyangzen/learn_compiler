# Research: sources/linux/drivers/usb/core/generic.c

## Purpose
This file implements the generic USB whole-device driver named `usb`. Its main role is to decide whether the generic driver should bind to a USB device, choose a configuration, set it, notify usbcore observers, and provide generic suspend/resume behavior for root hubs and normal devices.

## Important APIs and Data Structures
The exported `usb_choose_configuration()` chooses a configuration value for a `struct usb_device`. The file defines `usb_generic_driver`, a `struct usb_device_driver` with `match`, `probe`, `disconnect`, PM callbacks when enabled, and `supports_autosuspend = 1`. Internal helpers classify special first-interface descriptors: RNDIS, ActiveSync, audio, and UAC3 audio.

Other important functions are `usb_generic_driver_probe()`, `usb_generic_driver_disconnect()`, `usb_generic_driver_suspend()`, and `usb_generic_driver_resume()`. Matching is coordinated by `usb_generic_driver_match()` and `__check_for_non_generic_match()`, which ask `driver.c`'s USB bus and matching helpers whether any non-generic whole-device driver should get priority.

## Control Flow
`usb_generic_driver_match()` binds when `udev->use_generic_driver` is set or when no other registered USB device driver is applicable. `usb_generic_driver_probe()` skips configuration for unauthorized devices, otherwise calls `usb_choose_configuration()` and, when a nonnegative configuration is selected, calls `usb_set_configuration()`. Configuration errors other than disconnect are logged but not treated as fatal, and the device-add notification is sent regardless so user space can still manage the device.

`usb_choose_configuration()` first refuses to select a configuration if no whole-device driver is bound, returns zero for devices owned by another subsystem, and delegates to a driver-specific `choose_configuration()` callback if present. Its default policy rejects configurations that exceed available bus power, prefers UAC3 audio configurations when present while preserving first-config compatibility for non-UAC3 audio devices, skips Microsoft RNDIS/ActiveSync first configurations unless host support is enabled or it is the only config, prefers non-vendor-specific interface classes, and otherwise falls back to the first available configuration.

On disconnect or unbind, `usb_generic_driver_disconnect()` sends remove notification and unconfigures the device if it is still configured. PM suspend delegates root hubs to `hcd_bus_suspend()`, USB2 non-root freeze/prethaw to no-op, and other non-root devices to `usb_port_suspend()`. Resume similarly delegates root hubs to `hcd_bus_resume()` and normal devices to `usb_port_resume()`, then notifies usbfs.

## Dependencies
The implementation depends on USB descriptor parsing, configuration setting, bus-power accounting, device authorization and ownership state, driver-core bus iteration through `usb_bus_type`, whole-device matching from `driver.c`, HCD bus suspend/resume APIs from `hcd.c`, port suspend/resume helpers, usbfs notifications, and USB audio UAPI protocol constants.

## Integration Points
`driver.c` invokes `usb_generic_driver_probe()`, disconnect, suspend, and resume for generic-subclass device drivers and registers `usb_generic_driver` as the fallback whole-device driver. `hcd.c` exposes root-hub bus suspend and resume used by the generic PM callbacks. Configuration selection registers interfaces with the driver core through `usb_set_configuration()`, allowing interface drivers to bind after the generic device driver has configured the device.

## Risks
Configuration selection is policy-heavy and descriptor-driven, so broken descriptors can lead to suboptimal or failed configuration. The bus-power check is intentionally conservative in one direction and does not query live self-powered state. RNDIS/ActiveSync handling depends on build-time network-driver configuration. Probe logs but tolerates some configuration failures, which leaves recovery to user space. The generic driver must not preempt more specific whole-device drivers; that depends on correct `usb_driver_applicable()` behavior and the `use_generic_driver` fallback flag.

## Test and Build Signals
Build coverage requires USB core and, for suspend/resume paths, `CONFIG_PM`. Runtime signals include generic driver binding only when no specialized whole-device driver applies, expected configuration choices for multi-configuration devices, insufficient-power informational logs, correct RNDIS/ActiveSync behavior under builds with and without RNDIS host support, successful interface registration after `usb_set_configuration()`, usbfs suspend/resume notifications, and root-hub suspend/resume through HCD callbacks.
