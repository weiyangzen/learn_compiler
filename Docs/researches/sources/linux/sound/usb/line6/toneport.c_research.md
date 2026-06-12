# Research: sources/linux/sound/usb/line6/toneport.c

## Purpose
`toneport.c` is the Line 6 TonePort/GuitarPort/POD Studio USB driver. It provides 44.1 kHz 16-bit stereo PCM, monitor and capture-source mixer controls, device setup commands, optional LED class devices, and USB product binding for TonePort-style interfaces.

## Important APIs/Data Structures
- `enum line6_device_type` identifies GuitarPort, POD Studio, and TonePort variants.
- `struct usb_line6_toneport` embeds the Line 6 core object and tracks source, serial number, firmware version, type, and two LED objects.
- `struct toneport_led` wraps a `struct led_classdev` with Line 6 device state.
- `toneport_pcm_properties` defines two-channel 16-bit 44.1 kHz playback and capture.
- `toneport_send_cmd()` sends vendor control command `0x67`.
- ALSA controls implement `Monitor Playback Volume` and `PCM Capture Source`.
- LED helpers register red/green LED class devices and translate brightness into TonePort control commands.
- `toneport_setup()` writes host time, enables the device, initializes source selection and LEDs, then schedules PCM monitor startup.

## Control Flow
Probe calls `line6_probe()` with TonePort properties and `toneport_init()`. Initialization records the device type, installs disconnect/startup callbacks, initializes PCM, registers the monitor mixer control, conditionally registers source selection, reads serial and firmware data, conditionally registers LEDs, performs device setup, and registers the ALSA card.

The delayed startup callback acquires the monitor stream. Monitor control changes update `line6pcm->volume_monitor` and acquire or release the `LINE6_STREAM_MONITOR` stream. Source control validates the enumerated source index and sends the matching source command. LED brightness writes trigger `toneport_update_led()`. Reset resume repeats `toneport_setup()` and then uses the common Line 6 resume path.

## Dependencies
- Shared Line 6 driver, PCM, capture, and playback code.
- USB vendor control transfers through `usb_control_msg_send()`.
- ALSA control and card APIs.
- Linux LED class framework for GuitarPort and TonePort GX LED exposure.
- Timekeeping through `ktime_get_real_seconds()` for device time synchronization.

## Integration Points
This file registers a `Line6-TonePort` USB driver and supplies product-specific `line6_properties` to the shared core. Its software monitor control integrates with the monitor mixing path in `playback.c`; source selection maps ALSA mixer state to vendor commands. LED devices appear through the kernel LED subsystem and are removed on Line 6 disconnect.

## Risks
- Device setup uses magic vendor commands and a device timestamp register; failures can prevent card registration.
- LED registration is partial-state sensitive, so disconnect must only unregister successfully registered LEDs.
- Source selection is valid only for UX-style models; exposing it on the wrong type would send unsupported commands.
- The timestamp comment notes a 32-bit seconds overflow in year 2106.

## Test/Build Signals
Build signals include module registration as `TonePort USB driver` and linkage with LED support. Runtime signals include a 44.1 kHz stereo PCM device, functional monitor volume and source selector on supported models, LED class entries for GuitarPort/TonePort GX, successful reset resume, and no `send failed` control-transfer errors.
