# Research: sources/linux/drivers/usb/phy/phy.c

## Purpose

This file is the core registry and utility layer for the legacy `struct usb_phy` framework. It tracks registered USB PHYs, provides lookup and devres-managed acquisition helpers, initializes charger-current reporting, wires optional extcon notifiers, emits charger uevents, and exports common charger and event APIs to USB PHY and controller drivers.

## Important APIs/Data Structures

Global state is `phy_list`, protected by `phy_lock`. `struct phy_devm` stores devres-managed PHY/notifier ownership. Exported APIs include `usb_get_phy()`, `devm_usb_get_phy()`, `devm_usb_get_phy_by_node()`, `devm_usb_get_phy_by_phandle()`, `usb_put_phy()`, `usb_add_phy()`, `usb_add_phy_dev()`, `usb_remove_phy()`, `usb_phy_set_event()`, `usb_phy_set_charger_current()`, `usb_phy_get_charger_current()`, and `usb_phy_set_charger_state()`.

Charger state is held in fields of `struct usb_phy`: `chg_type`, `chg_state`, `chg_cur`, notifier chain, extcon device pointers, and `chg_work`.

## Control Flow

Registration initializes the PHY list node, charger defaults, optional extcon integration, notifier head, and then appends the PHY to the global list. `usb_add_phy()` enforces one PHY per `enum usb_phy_type`, while `usb_add_phy_dev()` registers a concrete device and assigns the `usb_phy` device type for uevent support.

Lookup by type scans the list, tries to pin the provider module, gets the device reference, and returns the PHY. Lookup by node or phandle verifies OF availability and returns `-EPROBE_DEFER` when the provider node exists but has not registered yet. Devres wrappers arrange `usb_put_phy()` and optional notifier unregistration at device detach.

Charger notification either derives type/state from extcon charger cables or uses a driver-supplied `charger_detect()` callback. Workqueue delivery notifies atomic subscribers with current limits and sends a `KOBJ_CHANGE` uevent carrying charger state/type strings.

## Dependencies

The file depends on Linux device, module, OF, extcon, workqueue, notifier, spinlock, and legacy USB PHY APIs. It assumes provider devices have valid `dev->driver->owner` when being acquired.

## Integration Points

PHY provider drivers call `usb_add_phy()` or `usb_add_phy_dev()` and `usb_remove_phy()`. Consumers such as controller drivers call `usb_get_phy()`, `devm_usb_get_phy()`, or phandle/node variants. Extcon-backed PHYs provide charger or ID/VBUS notifiers through fields in `struct usb_phy`. Power-supply users can register on the PHY notifier to receive current-limit changes.

## Risks

The global list is protected by a spinlock, but returned PHY objects rely on module/device reference handling; providers must register with a valid device and driver owner. `usb_add_phy()` rejects duplicate types, while `usb_add_phy_dev()` allows multiple device-backed PHYs, so consumers must choose the right lookup path. Extcon notifier setup has multiple optional branches and can fail registration during provider add. `usb_phy_uevent()` looks up the PHY by device and returns errors if removal races with uevent generation.

## Test/Build Signals

Build coverage requires `CONFIG_USB_PHY` style legacy PHY support and extcon definitions when extcon properties are used. Runtime signals include successful provider registration, successful consumer lookup without `-EPROBE_DEFER`, balanced `usb_put_phy()`, charger uevents with `USB_CHARGER_STATE` and `USB_CHARGER_TYPE`, and notifier callbacks receiving expected current values on charger present/absent transitions.
