# Research: sources/linux/include/linux/usb/of.h

## Purpose
Declares device-tree helpers for USB mode, PHY, OTG, port, interface, and companion-device discovery.

## Important APIs/Data Structures
Functions include `of_usb_get_dr_mode_by_phy`, `of_usb_host_tpl_support`, `of_usb_update_otg_caps`, `usb_of_get_connect_type`, `usb_of_get_device_node`, `usb_of_has_combined_node`, `usb_of_get_interface_node`, `usb_of_get_companion_dev`, and `of_usb_get_phy_mode`.

## Control Flow
USB controller, hub, or device code asks OF helpers for role mode, PHY interface mode, OTG capability flags, port connect type, child nodes for devices/interfaces, and companion devices. When OF or USB support is disabled, inline stubs return unknown, false, zero, or NULL.

## Dependencies
Depends on `CONFIG_OF`, `CONFIG_USB_SUPPORT`, USB core types, OTG definitions, and PHY mode enums.

## Integration Points
Bridges USB core/controller drivers with device-tree descriptions for dual-role controllers, embedded USB devices, port topology, and companion platform devices.

## Risks
Disabled stubs can hide missing OF support at build time. Incorrect device-tree nodes produce wrong role selection or missing companion devices. Returned node/device references must be managed according to OF/device rules in implementations.

## Test/Build Signals
Signals include builds with and without `CONFIG_OF`, role parsing from DT, PHY mode selection, OTG capability updates, onboard device node association, and interface-node lookup for composite USB devices.
