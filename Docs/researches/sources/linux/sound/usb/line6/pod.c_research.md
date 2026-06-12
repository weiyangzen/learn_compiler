# Research: sources/linux/sound/usb/line6/pod.c

## Purpose
`pod.c` is the USB driver for older Line 6 POD-family devices such as Bass PODxt, Pocket POD, PODxt, PODxt Live, and PODxt Pro. It binds USB IDs to Line 6 core properties, initializes PCM and MIDI/control support where available, exposes POD sysfs metadata, and manages monitor-volume control through POD SysEx messages.

## Important APIs/Data Structures
- `struct usb_line6_pod` embeds `struct usb_line6` and tracks monitor level, startup phase, serial number, firmware version, and device ID.
- `pod_pcm_properties` describes two-channel 24-bit packed PCM at the device-specific 39062/39063 Hz ratden rate.
- `line6_pod_process_message()` parses firmware version replies and POD system SysEx monitor messages.
- `pod_startup()` drives delayed version request, serial-number read, and ALSA card registration.
- `pod_set_system_param_int()` encodes integer system parameters into Line 6 SysEx nibbles.
- ALSA control callbacks implement `Monitor Playback Volume`.
- `pod_id_table` and `pod_properties_table` define USB matching, capabilities, altsettings, and endpoint addresses.

## Control Flow
USB probe calls `line6_probe()` with POD properties and `pod_init()`. Initialization installs the message and startup callbacks, adds the `pod` sysfs attribute group, initializes PCM via `line6_init_pcm()`, and registers the monitor mixer control. For control-capable devices it marks monitor level invalid and schedules delayed startup.

Startup first sends an asynchronous version request. When `line6_pod_process_message()` sees the matching version response, it records firmware and device IDs, advances startup, and schedules setup. Setup reads the serial number and registers the ALSA card. Separately, incoming POD system SysEx for `POD_MONITOR_LEVEL` updates the cached monitor volume. Mixer writes update the cache and send a system parameter SysEx to the device.

## Dependencies
- Line 6 core helpers from `driver.h`: probing, SysEx buffer allocation, raw/version requests, serial-number reads, and USB message handling.
- Shared Line 6 PCM initialization from `capture.h`/`playback.h`.
- ALSA card, control, and sysfs attribute APIs.
- Linux USB driver registration and module USB matching.

## Integration Points
The file registers as `Line6-POD` through the USB core and delegates common device setup to `line6_probe()`. Its property table tells the shared Line 6 core which control/audio endpoints and capabilities are present. The monitor control integrates with ALSA mixer userspace, while sysfs exposes `device_id`, `firmware_version`, and `serial_number` under the card device.

## Risks
- ALSA card registration is intentionally delayed because registering too early can trigger a PODxt Live device error; startup ordering is device-sensitive.
- Message parsing assumes fixed offsets in firmware-version and SysEx buffers.
- Pocket POD has no audio channel but still participates in the same property table, so capability flags must remain accurate.
- Monitor volume uses a cached value that can be stale until the device sends a system message or userspace writes the control.

## Test/Build Signals
Build signals include successful registration of the `Line6-POD` USB driver and linkage with the Line 6 core. Runtime signals include card registration after the delayed startup, populated `pod` sysfs files, working two-channel 24-bit PCM on audio-capable devices, ALSA mixer visibility for `Monitor Playback Volume`, and absence of POD startup or invalid-code errors.
