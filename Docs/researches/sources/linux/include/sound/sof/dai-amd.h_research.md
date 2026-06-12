# Research: sources/linux/include/sound/sof/dai-amd.h

## Purpose
Defines AMD ACP SOF DAI parameter payloads for regular ACP links, ACP DMIC, and ACP SoundWire instances.

## Important APIs/Data Structures
- Structures: `sof_ipc_dai_acp_params`, `sof_ipc_hdr`, `sof_ipc_dai_acpdmic_params`, `sof_ipc_dai_acp_sdw_params`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_DAI_AMD_H__`.

## Control Flow
AMD topology or machine code selects ACP DAI types and supplies channel count, TDM mode, PCM format, and SoundWire instance/link IDs through the generic SOF DAI config.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Included by `sof/dai.h` and consumed by AMD ACP SOF host and firmware DAI setup.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
