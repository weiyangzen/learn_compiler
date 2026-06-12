# Research: sources/linux/drivers/hid/hid-roccat-kone.c

## Purpose
This driver supports the original ROCCAT Kone mouse, including profile/settings storage, firmware/weight/status reads, tracking-control-unit calibration, active profile/DPI tracking, and special event forwarding through the ROCCAT char-device interface.

## Important APIs/Data Structures
`struct kone_device` caches five `struct kone_profile` entries, `struct kone_settings`, firmware version, actual profile/DPI, last mouse event, lock, and char-device state. USB helpers `kone_receive()` and `kone_send()` issue class/interface control transfers. `kone_check_write()` polls the firmware confirm-write command.

## Control Flow
Probe parses and starts HID, then initializes special handling only for the mouse-protocol interface. Initialization reads all five profiles, settings, and firmware version, derives active profile/DPI, and registers the `kone` ROCCAT class. Sysfs binary profile/settings reads are served from cache. Writes require whole structs, skip unchanged data, update hardware, and refresh cache. TCU activation sends a sequence of calibration commands, waits, rereads settings, updates checksum if needed, and writes back. Raw events filter duplicate noisy firmware button data, update active profile/DPI, and forward selected profile/DPI/macro/multimedia events.

## Dependencies
The driver depends on HID, USB control messaging, ROCCAT char-device APIs, ROCCAT common includes, and `hid-roccat-kone.h`.

## Integration Points
The class device exposes sysfs attributes through `roccat_connect()`. Generic HID continues processing mouse and keyboard reports because `kone_raw_event()` returns 0 after special handling.

## Risks
The driver stores cached configuration and assumes failed writes leave old device data valid. TCU calibration includes sleeps and device-specific command ordering. Raw-event duplicate filtering mutates the event buffer before generic processing. Profile indexes mix one-based firmware values with zero-based arrays.

## Test/Build Signals
Build should cover packed structs, bin attributes, and control-transfer helpers. Runtime validation requires profile/settings read/write, TCU calibration, weight/firmware reads, profile/DPI event updates, and no duplicate tilt/special events.
