# Research: sources/linux/include/linux/usb/quirks.h

## Purpose
Defines per-device USB quirk flags used by usbcore and class drivers to work around non-compliant devices.

## Important APIs/Data Structures
Quirk bits describe behaviors such as reset-resume needs, string descriptor avoidance, configuration/interface handling issues, delayed initialization, broken LPM, authorization/reset quirks, and other device-specific handling flags.

## Control Flow
Usbcore or driver ID tables attach quirk flags to a `usb_device`. Enumeration, configuration, reset, suspend/resume, descriptor fetching, and LPM logic check these flags before using standard behavior.

## Dependencies
Depends on USB core quirk assignment and device ID matching code.

## Integration Points
Used across hub, core, storage, HID, and controller paths to handle known broken hardware while preserving normal behavior for compliant devices.

## Risks
Quirk flags are global behavioral overrides; overbroad matching can degrade compliant devices. Removing or renumbering flags can break existing tables. Some quirks reduce power-management or descriptor functionality.

## Test/Build Signals
Signals include quirk table compilation, matching by VID/PID or interface, enumeration of known affected devices, suspend/resume behavior, and regression tests ensuring unaffected devices do not receive quirks.
