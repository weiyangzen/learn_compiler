# Research: sources/linux/include/linux/usb_usual.h

## Purpose
Defines the common USB mass-storage unusual-device flag list and exposes shared USB storage device-id declarations. It centralizes flag constants that describe device quirks for the usb-storage family.

## Important APIs/Data Structures
The `US_DO_ALL_FLAGS` macro enumerates quirk names and values, and `US_FLAG` expands it into an enum of `US_FL_*` constants. It also declares `usb_usual_ignore_device` and `usb_storage_usb_ids` after including `linux/usb/storage.h`.

## Control Flow
Preprocessor expansion generates the quirk enum. USB storage matching code uses the generated flags and device-id table to decide whether to bind, ignore, or apply special behavior for a device.

## Dependencies
Includes `linux/usb/storage.h` after defining the flag-generation macro sequence. It depends on the USB storage unusual-device table and USB interface matching code.

## Integration Points
Shared by usb-storage, UAS fallback decisions, and unusual-device handling paths that need consistent quirk flag names and values.

## Risks
The macro list is a shared ABI inside the storage drivers; renumbering or removing flags can break table interpretation. The include order matters because `storage.h` consumes the flag machinery. New quirks need clear device matching to avoid affecting unrelated devices.

## Test/Build Signals
Build signals are usb-storage and UAS-related compilation. Runtime signals include correct ignore decisions, quirk application for known devices, and regression testing of device-id table matching.
