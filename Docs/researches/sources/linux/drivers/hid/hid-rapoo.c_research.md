# Research: sources/linux/drivers/hid/hid-rapoo.c

## Purpose
This driver adds special handling for the Rapoo 2.4G receiver so mouse side buttons carried in raw report data are exposed as standard `KEY_BACK` and `KEY_FORWARD` input events.

## Important APIs/Data Structures
`rapoo_devices[]` matches `USB_VENDOR_ID_RAPOO` and `USB_DEVICE_ID_RAPOO_2_4G_RECEIVER`. `RAPOO_BTN_BACK` and `RAPOO_BTN_FORWARD` are bit masks in the second byte of report ID 1. The driver stores a separately allocated `struct input_dev` in HID driver data for use from `rapoo_raw_event()`.

## Control Flow
`rapoo_probe()` parses and starts the HID device, then restricts the extra input device to USB interface number 1. It allocates a managed input device, initializes identity fields, enables `EV_KEY`, `KEY_BACK`, and `KEY_FORWARD`, registers it, and stores it with `hid_set_drvdata()`. `rapoo_raw_event()` ignores events before driver data exists, then consumes report ID 1 when at least two bytes are present, reports the side-button bits, syncs the input device, and returns 1 to stop further processing for that report.

## Dependencies
The file depends on HID core parse/start hooks, USB interface inspection, input core device registration and key reporting, and IDs from `hid-ids.h`.

## Integration Points
The `hid_driver` exposes `.probe` and `.raw_event`. Generic HID still handles normal reports, while this driver synthesizes a second input device for the receiver's vendor-specific side-button report.

## Risks
The probe path returns success without stopping HID hardware when the USB interface is not number 1, so lifecycle correctness relies on the HID core remove path. Raw handling assumes `data[1]` bit layout for all matched receivers.

## Test/Build Signals
Compile coverage should verify HID, USB, and input APIs. Runtime testing needs the receiver attached, side-button presses observed through `evtest`, and confirmation that other reports still behave normally.
