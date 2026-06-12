# Research: sources/linux/drivers/staging/media/tegra-video/vip.c

## Purpose
Implements the Tegra VIP parallel video capture bridge as a V4L2 subdevice and host1x client, including DT endpoint parsing, media pad setup, async registration, and stream propagation to the upstream parallel source.

## Important APIs/Data Structures
Exports `tegra_vip_driver`. Internal ops include `tegra_vip_s_stream()` as the subdev video `.s_stream` callback, `tegra_vip_channel_of_parse()`, `tegra_vip_channel_init()`, and host1x client init/exit handlers. It consumes `struct tegra_vip_soc` and its `vip_start_streaming()` callback.

## Control Flow
Probe allocates the VIP device, stores SoC match data, and registers a host1x client. Host1x init parses a parallel endpoint, requires exactly sink/source pads, initializes a V4L2 subdev/media entity, and async-registers it. Stream-on resumes runtime PM, asks SoC code to start VIP hardware, then starts the previous subdevice; stream-off stops the previous subdevice and drops runtime PM.

## Dependencies
Depends on host1x, runtime PM, OF graph parsing, V4L2 fwnode/subdev/media APIs, and Tegra20 VIP SoC ops from `vip.h`/`tegra20.c`.

## Integration Points
Acts as the bridge entity between a parallel video source and VI capture channels. The VI graph builder discovers and links the VIP subdev through fwnode/media pads.

## Risks
The code requires two graph endpoints/pads and fails otherwise. Runtime PM is enabled after host1x client registration in probe, making ordering worth attention. Stream-on assumes the previous subdevice exists once media links are established.

## Test/Build Signals
Runtime logs include endpoint parse errors, wrong pad count, media entity initialization failure, async subdev registration failure, host1x client registration failure, and runtime PM errors.
