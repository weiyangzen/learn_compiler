# Research: sources/linux/sound/soc/fsl/imx-rpmsg.c

## Purpose
`imx-rpmsg.c` is the ASoC machine driver for i.MX RPMSG audio cards. It binds an RPMSG CPU DAI to an optional codec or dummy codec, configures DAI format, stream direction, card name/routing, optional low-power audio behavior, and codec sysclk setup.

## Important APIs/Data Structures
- `struct imx_rpmsg` owns one DAI link, card, optional codec sysclk, and low-power-audio flag.
- `imx_rpmsg_hw_params()` sets CPU and codec DAI formats and switches DSD streams to PDM format.
- `imx_rpmsg_late_probe()` sets codec sysclk and, when LPA is enabled, marks configured codec widgets ignore-suspend and strips system-sleep PM callbacks from the codec driver.
- `imx_rpmsg_probe()` constructs the DAI link from the CPU DAI name passed as platform data.

## Control Flow
Probe allocates link components, sets a default I2S codec-slave DAI format, resolves the CPU DAI by name, uses its OF node for reserved-memory, optional codec, platform channel name, stream direction, card name, routing, and low-power properties, then registers the card. Direction starts as disabled both ways, then `fsl,rpmsg-out` enables playback and `fsl,rpmsg-in` enables capture. Late probe applies codec ignore-suspend behavior and sysclk after components are bound. Runtime hw_params programs DAI formats.

## Dependencies
- Depends on `imx-pcm-rpmsg.h`, reserved-memory helpers, ASoC card utilities, and the `fsl_rpmsg` CPU DAI provider.
- Platform device is created by `imx-audio-rpmsg.c` with name `"imx-audio-rpmsg"`.
- Optional codec is read from the CPU DAI node's `audio-codec` phandle.

## Integration Points
- Its platform link name defaults to `"rpmsg-audio-channel"` or uses `fsl,rpmsg-channel-name`, matching the RPMSG PCM component platform driver.
- Integrates optional codec clock from the codec child node.
- DAPM widgets expose headphone, speaker, mic jack, and main mic endpoints.

## Risks
- Probe temporarily reassigns `card.dev->of_node` to the CPU DAI node and clears `pdev->dev.of_node` on exit, which is fragile if other code expects the original node.
- LPA modifies the codec driver's PM pointer globally, affecting all devices using that driver.
- Direction booleans are initialized as both-only flags, so DT must set at least one of `fsl,rpmsg-out` or `fsl,rpmsg-in`.

## Test/Build Signals
- Build requires RPMSG PCM definitions and ASoC core.
- Runtime signals include reserved-memory attachment, correct platform channel selection, card registration, and LPA behavior during system suspend.
- Tests should cover dummy-codec mode, real codec sysclk, DSD/PDM hw_params, playback-only, capture-only, and invalid no-direction DT.
