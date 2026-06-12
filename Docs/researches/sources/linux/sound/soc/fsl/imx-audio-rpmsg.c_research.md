# Research: sources/linux/sound/soc/fsl/imx-audio-rpmsg.c

## Purpose
`imx-audio-rpmsg.c` is the rpmsg bus glue for i.MX remote-processor audio. It binds rpmsg channels, creates child platform devices for the RPMSG PCM component and machine card, and dispatches remote responses and period notifications to the PCM RPMSG state machine.

## Important APIs/Data Structures
- `struct imx_audio_rpmsg` stores the child platform devices: `rpmsg_pdev` for the PCM component and `card_pdev` for the ASoC card.
- `imx_audio_rpmsg_cb()` handles inbound `struct rpmsg_r_msg` packets.
- `imx_audio_rpmsg_probe()` registers child devices named from `rpdev->id.name` and `"imx-audio-rpmsg"`.
- `imx_audio_rpmsg_id_table` matches `"rpmsg-audio-channel"` and `"rpmsg-micfil-channel"`.

## Control Flow
When an rpmsg channel appears, probe allocates private data, then registers a platform device for the channel-specific PCM service and another for the generic `imx-audio-rpmsg` machine driver. Incoming messages are split by header type: type C is an unsolicited period-done notification that updates the corresponding TX/RX tail under a stream lock and calls the registered PCM callback; type B is a command response copied to `info->r_msg` before completing `cmd_complete`. Remove unregisters both child devices.

## Dependencies
- Depends on the rpmsg core, platform-device registration, and the protocol structures from `imx-pcm-rpmsg.h`.
- Expects the child platform PCM driver to store `struct rpmsg_info` as platform driver data.
- Requires callbacks in `rpmsg_info` to be initialized before period notifications arrive.

## Integration Points
- Bridges the remote M-core rpmsg endpoint to `imx-pcm-rpmsg.c`.
- Instantiates the `imx-rpmsg.c` machine driver via the `"imx-audio-rpmsg"` platform device and passes the channel name as platform data.
- Uses completions in `struct rpmsg_info` to wake synchronous command senders.

## Risks
- Callback invocation assumes `info->callback[stream]` is valid; unexpected notifications before stream setup could fault.
- `platform_device_register_data()` failures are recorded but the function can continue to attempt the second device, so partial creation must be handled by remove or probe failure cleanup.
- RX period notification uses `info->num_period[1]`; this relies on `RX` equaling `1`.

## Test/Build Signals
- Build requires `CONFIG_RPMSG` and the i.MX RPMSG PCM protocol header.
- Runtime signals are creation of both child platform devices, successful command-response completions, and period elapsed callbacks during playback/capture.
- Useful tests are rpmsg channel hotplug/remove, playback over `"rpmsg-audio-channel"`, capture over `"rpmsg-micfil-channel"`, and timeout behavior when no response is returned.
