# Research: sources/linux/drivers/usb/common/usb-conn-gpio.c

## Purpose
This file implements a platform driver that detects USB connector role from ID and/or VBUS GPIOs, switches the USB role, optionally controls VBUS, and exposes charger online state through the power-supply class.

## Important APIs and Data Structures
The main state is `struct usb_conn_info`, which stores GPIO descriptors, IRQs, delayed detection work, the role switch, VBUS regulator, power-supply descriptor, and last role. Important functions are `usb_conn_detect_cable()`, `usb_conn_probe()`, `usb_conn_remove()`, suspend/resume callbacks, and `usb_charger_get_property()`. The platform driver matches `gpio-usb-b-connector`.

## Control Flow
Probe obtains optional `id` and `vbus` GPIOs, requires at least one, configures debounce, gets an optional VBUS regulator and required role switch, registers a USB power supply, requests threaded edge-triggered IRQs, and queues initial detection. Detection reads ID and VBUS, maps them to HOST, DEVICE, or NONE, disables old host VBUS if needed, calls `usb_role_switch_set_role()`, enables host VBUS for host mode, updates `last_role`, and notifies the charger power supply. Suspend either enables IRQ wake or disables IRQs and selects sleep pins; resume reverses that and queues detection.

## Dependencies
The driver depends on gpiod consumer APIs, IRQs, delayed work, USB role-switch APIs, regulator framework, power-supply class, IDA allocation, pinctrl PM helpers, OF platform matching, and string helpers.

## Integration Points
It bridges board-level connector GPIOs to the generic USB role-switch framework used by dual-role controllers. The power-supply registration lets charger or userspace code observe USB device/VBUS-online state. Device tree supplies the compatible string, GPIOs, role-switch link, and optional regulator.

## Risks
Role interpretation changes when only one GPIO is present: VBUS-only assumes ID high, while ID-only mirrors VBUS from ID. Regulator enable/disable ordering is tied to role changes and can leave power wrong if `usb_role_switch_set_role()` fails. Debounce support varies by GPIO controller, so the delayed-work fallback is important. IDA cleanup is manual and must match power-supply registration success.

## Test and Build Signals
Build signals require `CONFIG_USB_CONN_GPIO`, GPIOLIB, role-switch, regulator, and power-supply APIs. Runtime signals include IRQ firing on cable changes, role-switch state transitions, VBUS regulator toggling in host mode, `usb-charger-N` online property changes, wake-from-connector events when enabled, and clean remove without delayed-work use after free.
