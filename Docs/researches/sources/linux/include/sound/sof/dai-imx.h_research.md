# Research: sources/linux/include/sound/sof/dai-imx.h

## Purpose
Defines i.MX-specific SOF DAI parameters for ESAI, SAI, and MICFIL interfaces, including clock IDs/directions, TDM slots, mclk IDs, and PDM controller identifiers.

## Important APIs/Data Structures
- Structures: `sof_ipc_dai_esai_params`, `sof_ipc_hdr`, `sof_ipc_dai_sai_params`, `sof_ipc_dai_micfil_params`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_DAI_IMX_H__`.

## Control Flow
The host selects an i.MX DAI type and places one of these structs in the generic DAI config union; firmware configures the matching peripheral from the declared clocking and slot fields.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Included by `sof/dai.h` and used by SOF on NXP i.MX platforms.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
