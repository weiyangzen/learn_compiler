# Research: sources/linux/drivers/usb/storage/uas-detect.h

## Purpose
This header contains inline/static UAS detection helpers shared by `usb-storage` and the UAS driver. It decides whether an interface has a usable UAS alternate setting and whether the device/controller combination should bind to `uas` or fall back to `usb-storage`.

## Important APIs/Data Structures
- `uas_is_interface()` checks for mass-storage, SCSI subclass, UAS protocol.
- `uas_find_uas_alt_setting()` scans alternate settings for a UAS-capable interface.
- `uas_find_endpoints()` parses endpoint extra descriptors for UAS pipe usage IDs and requires command, status, data-in, and data-out pipes.
- `uas_use_uas_driver()` applies descriptor checks, controller capabilities, and quirk flags; it optionally returns adjusted flags via `flags_ret`.

## Control Flow
Detection first finds a UAS altsetting, then verifies all four UAS endpoints exist. It applies bridge-specific handling for ASMedia, Seagate, and a Realtek/HIKSEMI string match, then calls `usb_stor_adjust_quirks()`. If `US_FL_IGNORE_UAS`, missing scatter-gather, or missing SuperSpeed streams support applies, it returns false so usb-storage can bind instead.

## Dependencies
- Includes `<linux/usb.h>`, `<linux/usb/hcd.h>`, and `usb.h`.
- Uses USB descriptors, host-controller capabilities, endpoint companion stream information, and usb-storage quirk flags.

## Integration Points
- `usb.c` calls `uas_use_uas_driver()` during `storage_probe()` and refuses usb-storage binding when UAS should handle the device.
- `uas.c` calls the same helper in `uas_probe()` before switching altsettings and creating a SCSI host.
- UAS quirk files feed the `id->driver_info` flags consumed here.

## Risks
- Endpoint descriptor parsing assumes valid extra-descriptor lengths; malformed descriptors can cause false negatives.
- Device string matching for HIKSEMI MD202 is intentionally narrow and can miss rebranded firmware.
- Incorrect `US_FL_IGNORE_UAS` or host capability checks can bind devices to the wrong driver.
- Shared static helpers in a header duplicate code into each including translation unit.

## Test/Build Signals
- Build signal requires both `usb.c` and `uas.c` to compile when `CONFIG_USB_UAS` is enabled.
- Runtime signals include correct driver binding, warning messages for controller limitations, and successful fallback to usb-storage when UAS is ignored.
