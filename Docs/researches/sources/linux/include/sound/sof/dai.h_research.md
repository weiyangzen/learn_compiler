# Research: sources/linux/include/sound/sof/dai.h

## Purpose
Collects SOF IPC3 DAI type identifiers, generic DAI format flags, staged DAI configuration flags, and the union-based DAI config payload that embeds Intel, i.MX, AMD, and MediaTek DAI parameter blocks.

## Important APIs/Data Structures
- Structures: `sof_ipc_dai_config`, `sof_ipc_cmd_hdr`, `sof_ipc_dai_ssp_params`, `sof_ipc_dai_dmic_params`, `sof_ipc_dai_hda_params`, `sof_ipc_dai_alh_params`, `sof_ipc_dai_esai_params`, `sof_ipc_dai_sai_params`, `sof_ipc_dai_acp_params`, `sof_ipc_dai_acpdmic_params`, `sof_ipc_dai_mtk_afe_params`, `sof_ipc_dai_micfil_params`, and 3 more.
- Enums: `sof_ipc_dai_type`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_DAI_H__`, `SOF_DAI_FMT_I2S`, `SOF_DAI_FMT_RIGHT_J`, `SOF_DAI_FMT_LEFT_J`, `SOF_DAI_FMT_DSP_A`, `SOF_DAI_FMT_DSP_B`, `SOF_DAI_FMT_PDM`, `SOF_DAI_FMT_CONT`, `SOF_DAI_FMT_GATED`, `SOF_DAI_FMT_NB_NF`, `SOF_DAI_FMT_NB_IF`, `SOF_DAI_FMT_IB_NF`, `SOF_DAI_FMT_IB_IF`, `SOF_DAI_FMT_CBP_CFP`, and 19 more.

## Control Flow
Topology or machine setup chooses a DAI type and format, fills `sof_ipc_dai_config`, optionally marks the hw_params/hw_free/pause stage, then firmware interprets the union member matching `type`.

## Dependencies
Direct includes: `<sound/sof/header.h>`, `<sound/sof/dai-intel.h>`, `<sound/sof/dai-imx.h>`, `<sound/sof/dai-amd.h>`, `<sound/sof/dai-mediatek.h>`.

## Integration Points
Includes all platform-specific DAI headers in this group and forms the common DAI ABI between SOF topology, machine drivers, and firmware.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds. Many cross-referenced structures make partial updates risky unless all constructors/parsers are updated together.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
