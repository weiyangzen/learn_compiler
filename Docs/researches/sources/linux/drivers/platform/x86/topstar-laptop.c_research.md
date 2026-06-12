# Research: sources/linux/drivers/platform/x86/topstar-laptop.c

## Purpose

`topstar-laptop.c` implements ACPI extras support for Topstar laptops with HIDs `TPS0001` and `TPSACPI01`. It exposes hotkey notifications through the input subsystem and conditionally exposes software WLAN LED control for models with a defective hardware WLAN switch.

## Important APIs/Data Structures

- `struct topstar_laptop` is the per-device state, holding the ACPI device, an auxiliary platform device, input device, and optional LED class device.
- `topstar_keymap` maps ACPI notification values to Linux input keys such as brightness, volume, video switch, touchpad toggle, WLAN, browser, mail, and media keys. Some known noise events are explicitly ignored.
- `topstar_led_get` and `topstar_led_set` implement a `topstar::wlan` LED. The setter reads `GETX(0x83)` and toggles `FNCX(0x83)` only when the requested LED state differs from firmware state.
- `topstar_acpi_fncx_switch` enables or disables FNCX notifications by executing `FNCX` with `0x86` or `0x87`.
- `topstar_dmi_ids` enables `led_workaround` for board `U931` version `RVP7`.

## Control Flow

`topstar_laptop_init` first registers a simple platform driver named `topstar`, then registers the ACPI platform driver. In `topstar_acpi_probe`, the driver checks the DMI workaround table, allocates state, names/classes the ACPI device, enables FNCX notifications, creates a platform device, creates and registers the input device, and installs an ACPI notify handler. If the DMI workaround matched, it also registers the WLAN LED.

`topstar_acpi_notify` receives ACPI notification values. It suppresses every other duplicate `0x83` and `0x84` event, then passes the event to `sparse_keymap_report_event`. Unknown events are logged. Remove unregisters the optional LED, removes the ACPI notify handler, unregisters input and platform devices, disables FNCX notifications, and frees state.

## Dependencies

The driver depends on ACPI platform matching, DMI matching, input sparse-keymap helpers, the LED class, and platform device registration. Firmware methods `FNCX` and `GETX` are required for notification control and LED workarounds.

## Integration Points

- ACPI match table binds to `TPS0001` and `TPSACPI01`.
- Input integration provides `Topstar Laptop extra buttons`.
- LED integration exposes `topstar::wlan` only when the DMI workaround sets `led_workaround`.
- The auxiliary platform device provides the parent device for input and LED registration.

## Risks

- Duplicate filtering for events `0x83` and `0x84` uses static state inside the notify callback, so it is global rather than per device.
- LED control toggles a firmware method based on a readback convention (`0x30001` on, `0x30000` off); unexpected return values leave state unchanged without explicit diagnostics.
- `topstar_led_set` returns `-1` on ACPI failures instead of a specific errno.
- The driver has two platform drivers and a manually allocated platform device, so partial probe errors must unwind in the correct order.

## Test/Build Signals

Build coverage requires ACPI, DMI, input sparse-keymap, LED class, and platform device support. Runtime signals include successful binding to a Topstar ACPI HID, FNCX notification enablement, input device registration, correct sparse-keymap reporting for known event codes, duplicate suppression for volume events, and optional `topstar::wlan` LED registration on matching DMI systems.
