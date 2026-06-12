# Research: sources/linux/include/linux/usb/phy.h

## Purpose
Defines the legacy USB PHY abstraction used by host, gadget, OTG, charger, and extcon-aware controller drivers.

## Important APIs/Data Structures
Enums define PHY interface modes, event types, PHY type, and OTG states. `struct usb_phy_io_ops` provides low-level register read/write. `struct usb_charger_current` stores charger current ranges. `struct usb_phy` carries device identity, type, last event, OTG pointer, I/O ops, extcon notifiers, charger state/current, notifier chain, root-hub port status/change, list linkage, and callbacks for init/shutdown, VBUS, power, suspend, wakeup, connect/disconnect, and charger detection.

## Control Flow
PHY providers register with `usb_add_phy` or `usb_add_phy_dev`. Controller drivers acquire a PHY, initialize it, control VBUS/power/suspend/wakeup, register notifiers, and notify connect/disconnect events. Charger events update current/state and may be delivered through extcon or the notifier chain.

## Dependencies
Depends on extcon, notifier chains, USB core types, and UAPI USB charger definitions. Provider lookup APIs are stubbed to `-ENXIO` or no-op when `CONFIG_USB_PHY` is disabled.

## Integration Points
Integrates USB controllers with board PHY drivers, OTG state, charger detection, extcon cable events, and root-hub status propagation.

## Risks
This abstraction is callback-heavy and many operations are optional. Disabled stubs can hide missing PHY support. Charger current and VBUS control have power-safety implications. Notifier users must handle PHY lifetime and event ordering.

## Test/Build Signals
Signals include builds with/without `CONFIG_USB_PHY`, PHY provider registration, controller lookup by type/phandle/node, VBUS on/off, suspend/wakeup, charger current reporting, extcon event propagation, and connect/disconnect notifications.
