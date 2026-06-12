# Research: sources/linux/sound/hda/core/hda_bus_type.c

## Purpose
This file defines and registers the Linux device-model bus type for HD-audio codec devices. It provides driver matching by HDA vendor/revision IDs and emits modalias strings for module autoloading.

## Important APIs/Data Structures
- `hdac_get_device_id()` scans a driver's `hda_device_id` table for a codec vendor ID and optional revision match.
- `snd_hda_bus_type` is the exported `struct bus_type` named `hdaudio`.
- `hda_bus_match()` enforces matching HDA device type and driver type before using custom or table-based matching.
- `hda_uevent()` emits `MODALIAS=` using `snd_hdac_codec_modalias()`.

## Control Flow
At subsystem init, `hda_bus_init()` registers `snd_hda_bus_type`. When driver core matches a device and driver, `hda_bus_match()` converts them to HDA types, rejects mismatched device types, calls a driver-specific match callback if present, otherwise scans the ID table. Uevent generation formats the codec modalias and adds it to the uevent environment. Module exit unregisters the bus.

## Dependencies
The file depends on Linux device model, module/device ID infrastructure, and HDA core device helpers. It relies on `snd_hdac_codec_modalias()` from `device.c` for userspace module alias generation.

## Integration Points
`snd_hdac_device_init()` assigns codec devices to this bus. Base and extended HDA codec drivers register as `hdac_driver` instances on this bus. Module autoloading uses the emitted `hdaudio:v...` modalias.

## Risks
Both device and driver type must be correct; otherwise valid IDs will not match. The default table matcher requires an exact vendor ID and optional revision match, so broad/custom matching must be implemented through `hdrv->match`. The function has an unreachable `return 1` after the match branches, but behavior is determined before that line.

## Test/Build Signals
Build signals include exported `snd_hda_bus_type` and `hdac_get_device_id()` resolving for codec drivers. Runtime signals include `hdaudio` bus registration, codec uevents containing the expected modalias, and automatic binding of codec drivers whose ID tables match discovered codec IDs.
