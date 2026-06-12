# Research: sources/linux/drivers/hid/hid-samsung.c

## Purpose

`hid-samsung.c` supports several Samsung special HID devices: an IrDA remote reported as a Cypress USB mouse, a Creative/Samsung wireless keyboard-mouse combo, Samsung wireless keyboards, gamepads, action mouse, universal keyboard, and multi-HOGP keyboard. Its main work is descriptor repair and nonstandard usage-to-key mapping.

## Important APIs/Data Structures

- `samsung_irda_report_fixup()` patches four known Samsung IrDA descriptor variants by descriptor size and byte pattern.
- `samsung_report_fixup()` delegates IrDA USB descriptors to the IrDA repair helper.
- `samsung_kbd_mouse_input_mapping()`, `samsung_kbd_input_mapping()`, `samsung_gamepad_input_mapping()`, `samsung_actionmouse_input_mapping()`, and `samsung_universal_kbd_input_mapping()` map vendor/nonstandard consumer usages to Linux input key codes.
- `samsung_input_mapping()` dispatches mapping by `hdev->product`.
- `samsung_probe()` parses, adjusts the connection mask for one IrDA descriptor variant, and starts HID hardware.
- `samsung_devices[]` lists USB and Bluetooth product IDs.

## Control Flow

On probe, the driver parses the report descriptor. If the device is the USB IrDA remote, non-USB transport is rejected, and the 184-byte variant disables hidinput while forcing hiddev because the repaired vendor report is intended for user-space reconstruction. The hardware then starts with the computed connection mask. During descriptor parsing, the IrDA fixup recognizes known bad report ranges and corrects logical minimum/maximum or report field size/count/type bytes. During HID input mapping, the top-level dispatcher chooses the product-specific mapping function. Each mapper accepts only the expected HID usage pages and returns handled after calling `hid_map_usage_clear()` for special consumer, keyboard, button, or gamepad usages.

## Dependencies

The file depends on HID core callbacks, USB interface inspection for the keyboard/mouse combo interface number, and Linux input key constants. Device IDs are provided by `hid-ids.h`; USB transport helpers come through `<linux/usb.h>` and HID helpers.

## Integration Points

The registered `samsung_driver` provides `.report_fixup`, `.input_mapping`, and `.probe`. Descriptor fixups run before HID parsing completes. Input mapping integrates with HID input device creation and exposes the corrected keys through evdev. The IrDA 184-byte path integrates with hiddev instead of hidinput to preserve vendor-specific report access for user space.

## Risks

Most descriptor fixes are hard-coded by size and offsets, so unrecognized firmware variants will not be repaired. Product-based dispatch may map usages incorrectly if a device reuses an ID with a different report layout. Some mappings use raw numeric key codes rather than symbolic constants, which makes review and compatibility harder. The keyboard/mouse combo mapping assumes a USB parent interface and interface number 1.

## Test/Build Signals

Build signals are successful compilation of the `samsung` HID driver and HID device table. Runtime signals include IrDA descriptor variants parsing without rejected report fields, the 184-byte IrDA device exposing hiddev as intended, and Samsung keyboards/gamepads producing expected Linux keys such as menu, homepage, language, brightness, trigger-happy keys, and gamepad buttons.
