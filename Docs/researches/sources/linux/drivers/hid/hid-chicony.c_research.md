# Research: sources/linux/drivers/hid/hid-chicony.c

## Purpose

`hid-chicony.c` supports several Chicony special devices, including tactical pads, wireless keyboards, and Acer Switch 12 keyboard interfaces. It remaps vendor usages to Linux keys, synthesizes an RF-kill key event from wireless radio control reports, and fixes a descriptor range that exceeds HID core limits.

## Important APIs/Data Structures

- `CH_WIRELESS_CTL_REPORT_ID` identifies the wireless radio control report.
- `ch_report_wireless()` turns a matching wireless-control report into a press and release of `KEY_RFKILL`.
- `ch_raw_event()` routes reports with application `HID_GD_WIRELESS_RADIO_CTLS` to the wireless handler.
- `ch_input_mapping()` maps Microsoft-vendor usages to mouse button and hotkey keycodes such as `BTN_1`, `KEY_WLAN`, brightness keys, display off, camera, and `KEY_PROG1`.
- `ch_switch12_report_fixup()` clamps an Acer Switch 12 interface descriptor's usage and logical maximum from `0x7fff` to `0x2fff`.

## Control Flow

Probe rejects non-USB devices, sets `HID_QUIRK_INPUT_PER_APP`, parses the descriptor, and starts HID hardware. Descriptor fixup only applies to USB interface number 1 and the Acer Switch 12 product when the expected bytes are present. Input mapping runs during hid-input setup and handles vendor usages. Raw events inspect the report application and synthesize RF-kill events through the report field's attached input device.

## Dependencies

The driver uses HID core, USB interface inspection, input event reporting, module infrastructure, and `hid-ids.h`. It relies on `to_usb_interface()` and therefore explicitly validates that the device is USB before probing.

## Integration Points

It binds Chicony tactical pad, wireless keyboard variants, and Acer Switch 12 IDs. It integrates with hid-input through per-application input devices, remapped vendor keys, and synthetic RF-kill events. Descriptor fixup keeps the Acer Switch 12 report within HID core's maximum usage handling.

## Risks

The raw-event RF-kill path assumes `report->field[0]->hidinput` is present and valid; it logs and ignores otherwise. The Switch 12 descriptor fix is tied to interface number and offsets, so alternate firmware may not be corrected. Returning `1` from `ch_report_wireless()` consumes the original report, which is appropriate only if no other consumer needs it. USB-only probing is required because the fixup dereferences USB interface data.

## Test/Build Signals

The module registers through `module_hid_driver(ch_driver)` and exports a HID device table. Runtime validation should include USB-only probe acceptance, Acer Switch 12 descriptor fixup, vendor hotkey remapping, `KEY_RFKILL` press/release synthesis from wireless reports, and per-application input device behavior from `HID_QUIRK_INPUT_PER_APP`.
