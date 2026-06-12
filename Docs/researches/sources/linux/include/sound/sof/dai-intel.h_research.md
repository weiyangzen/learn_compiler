# Research: sources/linux/include/sound/sof/dai-intel.h

## Purpose
Defines Intel-specific SOF DAI configuration payloads for SSP, HDA, ALH, and DMIC links, including SSP clock quirks and detailed DMIC PDM/FIR/CIC configuration.

## Important APIs/Data Structures
- Structures: `sof_ipc_dai_ssp_params`, `sof_ipc_hdr`, `sof_ipc_dai_hda_params`, `sof_ipc_dai_alh_params`, `sof_ipc_dai_dmic_pdm_ctrl`, `sof_ipc_dai_dmic_params`.
- Key macros/constants include `__INCLUDE_SOUND_SOF_DAI_INTEL_H__`, `SOF_DAI_INTEL_SSP_QUIRK_TINTE`, `SOF_DAI_INTEL_SSP_QUIRK_PINTE`, `SOF_DAI_INTEL_SSP_QUIRK_SMTATF`, `SOF_DAI_INTEL_SSP_QUIRK_MMRATF`, `SOF_DAI_INTEL_SSP_QUIRK_PSPSTWFDFD`, `SOF_DAI_INTEL_SSP_QUIRK_PSPSRWFDFD`, `SOF_DAI_INTEL_SSP_QUIRK_LBM`, `SOF_DAI_INTEL_SSP_FRAME_PULSE_WIDTH_MAX`, `SOF_DAI_INTEL_SSP_SLOT_PADDING_MAX`, `SOF_DAI_INTEL_SSP_MCLK_0_DISABLE`, `SOF_DAI_INTEL_SSP_MCLK_1_DISABLE`, `SOF_DAI_INTEL_SSP_CLKCTRL_MCLK_KA`, `SOF_DAI_INTEL_SSP_CLKCTRL_BCLK_KA`, and 6 more.

## Control Flow
Intel SOF topology fills the relevant parameter struct inside `sof_ipc_dai_config`; firmware consumes clock, frame, TDM, MCLK/BCLK, link DMA, or DMIC controller fields when configuring hardware.

## Dependencies
Direct includes: `<sound/sof/header.h>`.

## Integration Points
Used through `sof/dai.h` by Intel SOF machine/topology paths and firmware DAI setup code.

## Risks
Most structures are firmware/host ABI payloads, so field order, integer width, padding, and command-bit definitions must remain stable across kernel and firmware builds.

## Test/Build Signals
Build signals are compile coverage of SOF host drivers and any firmware/topology ABI users. Runtime signals include successful firmware boot, topology load, IPC command/reply exchange, suspend/resume, stream start/stop, and trace/debug output matching the declared payloads.
