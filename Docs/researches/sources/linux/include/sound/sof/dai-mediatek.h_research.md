# Research: sources/linux/include/sound/sof/dai-mediatek.h

## Purpose
Defines the MediaTek AFE SOF DAI parameter payload carrying the AFE hardware configuration word.

## Important APIs/Data Structures
- Structures: `sof_ipc_dai_mtk_afe_params`, `sof_ipc_hdr`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_DAI_MEDIATEK_H__`.

## Control Flow
MediaTek SOF DAI setup embeds `sof_ipc_dai_mtk_afe_params` in the generic DAI config so firmware can apply platform-specific AFE configuration.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Included by `sof/dai.h` for MediaTek SOF platform support.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
