# Research: sources/linux/drivers/hid/hid-plantronics.c

## Purpose

This driver normalizes Plantronics USB HID headset controls. It maps vendor-specific volume and microphone mute usages to standard Linux key events, preserves standard consumer/telephony behavior, handles special product types, and filters rapid duplicate key presses.

## Important APIs and Data Structures

`struct plt_drv_data` stores decoded device type, last key timestamp, duplicate-key timeout, and last key code. `plantronics_device_type()` derives either the product id or a primary vendor collection usage. `plantronics_input_mapping()` decides whether usages are ignored, defaulted, or explicitly mapped. `plantronics_event()` suppresses repeated key presses within `PLT_DOUBLE_KEY_TIMEOUT`.

The driver uses a HID usage table to restrict event filtering to volume/mute and Plantronics vendor controls.

## Control Flow

Probe allocates driver data, parses the HID descriptor, decodes the device type from collections or product id, initializes duplicate-key timing, stores drvdata, and starts HID with forced HID input and hiddev connections.

During input mapping, joystick applications are left to default handling for push-to-talk products. Product-id style devices, such as BT300 and DA60 cases, receive special default/mute behavior. Vendor-page devices that are not basic telephony compliant map Plantronics volume up/down and mic mute usages to `KEY_VOLUMEUP`, `KEY_VOLUMEDOWN`, and `KEY_MICMUTE`. Unwanted controls return -1.

During event handling, key presses are compared to the last key and timestamp; a repeated same-key press within the configured jiffy timeout is consumed.

## Dependencies

The driver depends on HID core, module infrastructure, jiffies/time helpers, and Plantronics ids from `hid-ids.h`. It uses Linux input key constants via HID mapping helpers.

## Integration Points

The binding table matches all Plantronics USB products. The HID usage table ensures only relevant controls enter the custom event filter. User space sees normalized volume/mute keys through the input subsystem and can still access HID/hiddev where forced by probe.

## Risks

Device-type detection depends on collection usage pages and product-id ranges. Mapping rules intentionally ignore unsupported usages, so overly broad ignoring could hide useful controls. Duplicate-key filtering depends on HZ resolution; when jiffies cannot represent the 5 ms timeout, filtering is disabled.

## Test and Build Signals

Runtime signals include correct `plt_type` debug output, expected key mappings for standard and vendor controls, no duplicate key events for devices that emit rapid repeats, and preserved default handling for compliant consumer/telephony controls and PTT joystick interfaces.
