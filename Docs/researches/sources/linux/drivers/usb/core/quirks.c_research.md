# Research: sources/linux/drivers/usb/core/quirks.c

## Purpose
`quirks.c` detects and manages USB device quirks. It combines a static device table, static interface table, AMD-specific resume workaround table, endpoint-ignore table, and a dynamic module parameter for VID/PID quirk overrides.

## Important APIs/Data Structures
- `struct quirk_entry { vid, pid, flags }` stores dynamic parameter entries.
- `quirks_param_set()` parses `quirks=vendorID:productID:quirks` strings into `quirk_list`.
- `usb_quirk_list[]`, `usb_interface_quirk_list[]`, `usb_amd_resume_quirk_list[]`, and `usb_endpoint_ignore[]` hold static match data.
- `usb_endpoint_is_ignored()` identifies endpoint descriptors skipped for devices marked with endpoint-ignore behavior.
- `usb_detect_quirks()` sets `udev->quirks` early in enumeration and adjusts USB persist defaults.
- `usb_detect_interface_quirks()` applies interface-based quirks after configuration descriptors are available.
- `usb_release_quirk_list()` frees dynamic quirk storage.

## Control Flow
The `quirks` parameter setter copies the string, counts comma-separated entries, reallocates the dynamic list, parses VID/PID hex fields, converts flag characters into `USB_QUIRK_*` bits, and shrinks `quirk_count` if parsing stops early. Static detection walks USB ID tables and ORs `driver_info` flags for matching device descriptors and, where requested, matching interface descriptors. Dynamic quirks are XORed into the final quirk mask, allowing parameter entries to add or toggle bits. Interface quirks are applied later and ORed into `udev->quirks`.

## Dependencies
- USB matching helpers `usb_match_device()` and `usb_match_one_id_intf()`.
- USB quirk flag definitions from `linux/usb/quirks.h`.
- Module parameter infrastructure from `linux/moduleparam.h`.
- HCD information for AMD resume workaround detection through `bus_to_hcd()`.

## Integration Points
- Enumeration calls `usb_detect_quirks()` after reading the device descriptor.
- Configuration parsing calls `usb_endpoint_is_ignored()` for known broken endpoint descriptors.
- Later descriptor parsing or interface setup can call `usb_detect_interface_quirks()`.
- Other core files read `udev->quirks` to alter string fetching, control-message delays, LPM, reset behavior, set-interface handling, and persist policy.

## Risks
- The dynamic parameter uses XOR semantics, which can surprise users expecting pure addition.
- New static table entries must remain ordered by vendor, product, and class as documented.
- Some quirks change enumeration timing or descriptor parsing; an incorrect match can hide endpoints, disable LPM, force reset behavior, or alter configuration handling.
- Dynamic list updates are mutex-protected, but active devices keep their already-detected quirk masks until redetected by lifecycle events.

## Test/Build Signals
- Build coverage comes with usbcore and quirk flag definitions.
- Validate parsing of empty, single, and comma-separated `quirks=` values; static matches; interface matches after descriptors; endpoint-ignore devices; and AMD root-hub resume quirk conditions.
