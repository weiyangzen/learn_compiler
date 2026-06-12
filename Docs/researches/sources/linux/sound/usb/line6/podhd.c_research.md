# Research: sources/linux/sound/usb/line6/podhd.c

## Purpose
`podhd.c` supports Line 6 POD HD and POD X3-family USB devices. It maps product IDs to endpoint/capability tables, configures PCM formats, optionally claims separate control interfaces, exposes device metadata, initializes device/control state, and provides a monitor-volume mixer control for hardware-monitor capable models.

## Important APIs/Data Structures
- `struct usb_line6_podhd` embeds the Line 6 core object and stores serial number, firmware version, and monitor level.
- `podhd_pcm_properties` defines stereo 24-bit packed 48 kHz PCM; `podx3_pcm_properties` changes capture to eight channels for POD X3/X3 Live.
- `podhd_dev_start()` sends vendor control messages, reads firmware/version data, and performs device startup reads.
- `podhd_startup()` runs device startup, reads the serial number, and registers the ALSA card.
- `podhd_disconnect()` releases claimed data/control interfaces.
- `podhd_set_monitor_level()` sends a raw 16-byte control message with a lookup-table float value from 0.0 to 1.0.
- `podhd_id_table` and `podhd_properties_table` bind products to Line 6 capabilities, altsettings, control interface numbers, and endpoint addresses.

## Control Flow
Probe delegates to `line6_probe()` with `podhd_init()`. Initialization installs startup/disconnect callbacks, claims the control interface for devices with `LINE6_CAP_CONTROL`, adds sysfs attributes for devices with `LINE6_CAP_CONTROL_INFO`, initializes PCM for PCM-capable devices, and adds the hardware monitor mixer control for `LINE6_CAP_HWMON_CTL`.

Devices without control-info support register the ALSA card immediately. Devices that need metadata startup schedule delayed startup; `podhd_startup()` performs vendor setup, reads serial number, and registers the card. Monitor mixer writes clamp values to the 0-100 lookup table, encode the selected IEEE float bytes in the raw control message, send it, and update the cached level.

## Dependencies
- Line 6 core helpers: `line6_probe()`, `line6_disconnect()`, power management callbacks, `line6_init_pcm()`, `line6_read_data()`, `line6_read_serial_number()`, and `line6_send_raw_message()`.
- USB control transfer helpers `usb_control_msg_send()` and `usb_control_msg_recv()`.
- ALSA PCM/control/sysfs APIs.
- The USB core interface-claim/release APIs for multi-interface devices.

## Integration Points
The property table is the key integration surface with the shared Line 6 core, selecting audio endpoints, control endpoints, and behavior flags such as `LINE6_CAP_IN_NEEDS_OUT`. The file contributes ALSA card metadata through sysfs, UAC-like PCM definitions through `line6_init_pcm()`, and mixer controls through ALSA control registration.

## Risks
- Separate control-interface claiming must be paired with release; missing release can block other drivers or later probes.
- `podhd_dev_start()` uses device-specific vendor commands and fixed memory reads whose failure prevents metadata startup.
- Monitor level transmission depends on a hard-coded float lookup and raw message layout.
- POD X3 capture exposes eight channels while other HD devices expose two, so property selection by `driver_info` must stay correct.

## Test/Build Signals
Build signals include successful module registration as `Line 6 PODHD USB driver`. Runtime signals include correct ALSA card registration timing, available `podhd/firmware_version` and `podhd/serial_number` where supported, 48 kHz 24-bit PCM with expected channel counts, working monitor control on HWMON_CTL devices, and clean disconnect/replug of claimed interfaces.
