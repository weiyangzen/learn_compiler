# Research: sources/linux/sound/soc/sof/intel/apl.c

## Purpose
This file specializes the common HDA SOF operation table for ApolloLake and GeminiLake. It selects IPC3 or IPC4 doorbell, send, dump, and power-state callbacks and publishes the ApolloLake hardware descriptor used by PCI matching code.

## Important APIs/Data Structures
`sof_apl_ops` is a mutable `struct snd_sof_dsp_ops` initialized from `sof_hda_common_ops`. `sof_apl_ops_init()` fills in APL-specific callbacks. `apl_dsp_debugfs` exposes HDA, PP, and DSP BAR regions. `apl_chip_info` is a `struct sof_intel_dsp_desc` describing two cores, IPC registers, ROM status, SSP layout, D0I3 offset, quirks, interrupt checker, code-loader initialization, power-down, and platform string.

## Control Flow
Initialization copies the HDA common operations first. IPC3 platforms install `hda_dsp_ipc_irq_thread`, `hda_dsp_ipc_send_msg`, `hda_ipc_dump`, and IPC3 power-state handling. IPC4 platforms allocate `struct sof_ipc4_fw_data`, set the manifest header offset, select the cAVS 1.5 mtrace type, provide external library loading, and install IPC4 send/IRQ/dump/power callbacks. Both paths then attach DAI ops, debug maps, cold-boot firmware run, post-firmware-run, and core-get handling.

## Dependencies
The file depends on HDA common helpers, IPC4 private data, SOF private data, HDA register definitions, and the SOF audio layer. Its operation table relies on `hda_set_dai_drv_ops`, `hda_dsp_cl_boot_firmware`, `hda_dsp_post_fw_run`, `hda_dsp_core_get`, and IPC helper functions from HDA common code.

## Integration Points
`sof_apl_ops_init()` is called by ApolloLake/GeminiLake PCI platform setup before the SOF core uses the ops table. `apl_chip_info` is consumed by platform descriptors to configure core masks, IPC register addresses, clock/power behavior, and quirks.

## Risks
`sof_apl_ops` is global mutable state, so initialization order and per-device IPC type matter. IPC4 allocation stores data in `sdev->private`; cleanup must be paired through HDA DAI ops cleanup paths. The chip descriptor uses the `SOF_INTEL_PROCEN_FMT_QUIRK`, so stream setup paths must honor APL-specific stream-format restrictions.

## Test/Build Signals
Build coverage requires `CONFIG_SND_SOC_SOF_INTEL_APL`. Runtime signals include successful ops initialization for both IPC3 and IPC4, visible debugfs regions named `hda`, `pp`, and `dsp`, and firmware boot through `hda_dsp_cl_boot_firmware`.
