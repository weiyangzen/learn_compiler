# Research: sources/linux/drivers/platform/x86/asus-wmi.h

## Purpose

`asus-wmi.h` defines the private interface used by ASUS platform-specific drivers to register with the shared `asus-wmi.c` implementation. It carries key constants, quirk descriptions, callback contracts, and registration functions that let model drivers reuse common ASUS WMI input, LED, rfkill, backlight, profile, and sysfs logic.

## Important APIs and Data Structures

- `ASUS_WMI_KEY_IGNORE` is the sentinel returned through a key filter when a WMI event should be dropped.
- `ASUS_WMI_KEY_ARMOURY`, `ASUS_WMI_BRN_DOWN`, and `ASUS_WMI_BRN_UP` define ASUS-specific key/event constants used by consumers.
- `enum asus_wmi_tablet_switch_mode` describes how tablet mode should be sourced: no switch, keyboard dock device ID, lid-flip device ID, or ROG lid-flip device ID.
- `struct quirk_entry` collects per-model behavior flags and values: wireless hotplug, scalar brightness, backlight power storage, WMI backlight forcing, ALS forcing, fan ignore, i8042 E1 filtering, WLAN event mapping, tablet switch mode, WAPF setting, display-toggle suppression, and XUSB2PR port routing.
- `struct asus_wmi_driver` is the caller-provided registration object. It stores cached brightness/power values, driver identity, event GUID, input keymap metadata, quirks, optional key and i8042 filters, optional probe and quirk-detection callbacks, and the platform driver/device owned by the shared implementation.
- `asus_wmi_register_driver()` and `asus_wmi_unregister_driver()` are the primary lifecycle APIs.

## Control Flow

The header itself has no executable flow, but it defines the registration contract. A model driver fills `struct asus_wmi_driver` with identity, WMI event GUID, sparse keymap, input names, quirk pointer, and optional callbacks. It then calls `asus_wmi_register_driver()`. The common implementation uses this data to create a platform driver, create a platform device, probe WMI GUIDs, initialize common subsystems, install event handling, and later remove all resources through `asus_wmi_unregister_driver()`.

Key events can be modified by the optional `key_filter`, which receives pointers to the event code, input value, and autorelease flag. If it stores `ASUS_WMI_KEY_IGNORE` in the code, the shared event handler suppresses the input event. The optional `i8042_filter` allows a model driver to install a standard PS/2 keyboard filter alongside WMI handling.

## Dependencies

The header depends on `linux/platform_device.h` for platform driver/device fields and `linux/i8042.h` for the optional filter type. It forward declares `struct module`, `struct key_entry`, and `struct asus_wmi` to avoid forcing heavier dependencies into every consumer.

## Integration Points

- Included by `asus-wmi.c` and ASUS model-specific WMI drivers.
- Bridges sparse-keymap input definitions from model drivers into the shared event dispatcher.
- Carries quirk data that directly controls initialization paths for wireless, display, fan, tablet, and keyboard behavior.
- Exposes the one-driver registration model implemented by the shared ASUS WMI core.

## Risks

- `struct quirk_entry` fields are broad and firmware-specific; adding or reinterpreting fields can change behavior across many ASUS systems.
- `struct asus_wmi_driver` stores mutable runtime cache values and registration-owned platform fields, so consumers must treat the object as long-lived for the driver's lifetime.
- The key-filter callback mutates event values by pointer; incorrect filters can suppress keys, break autorelease, or report wrong values.
- The header does not enforce initialization of the quirk pointer or event GUID; the common implementation expects valid model data.

## Test and Build Signals

- Build coverage should include every consumer that initializes `struct asus_wmi_driver`, because field additions or signature changes require coordinated updates.
- ABI-like compatibility within the kernel tree matters for exported registration functions and optional callback types.
- Runtime signals are indirect: successful ASUS WMI platform registration, expected keymap events, tablet switch behavior, i8042 filter installation, and quirk-controlled feature visibility all validate this contract.
