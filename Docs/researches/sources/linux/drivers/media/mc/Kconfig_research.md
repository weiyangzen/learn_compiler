# Research: sources/linux/drivers/media/mc/Kconfig

## Purpose
This Kconfig fragment adds the DVB-facing media-controller option used by the media controller core. It lets DVB support participate in media-controller graph exposure when both media-controller and DVB core support are enabled.

## Important APIs/Data Structures
- `config MEDIA_CONTROLLER_DVB` is a boolean option labelled experimental.
- The option depends on `MEDIA_CONTROLLER && DVB_CORE`.

## Control Flow
There is no runtime control flow. The file contributes one build-time configuration symbol to the media subsystem Kconfig tree.

## Dependencies
- Requires the generic media-controller API to be enabled.
- Requires DVB core support.

## Integration Points
- Downstream DVB drivers and common media code can test `CONFIG_MEDIA_CONTROLLER_DVB` to include media-controller support for DVB objects.
- It is sourced from the broader media Kconfig hierarchy, not directly from driver code.

## Risks
- The option is explicitly experimental, so enabling it may expose incomplete DVB graph behavior.
- Build coverage must include both enabled and disabled values because code may be conditionally compiled by this symbol.

## Test/Build Signals
- Kconfig tests should verify the symbol is visible only when `MEDIA_CONTROLLER` and `DVB_CORE` are enabled.
- Build testing should cover media-controller-only, DVB-only, and combined configurations.
