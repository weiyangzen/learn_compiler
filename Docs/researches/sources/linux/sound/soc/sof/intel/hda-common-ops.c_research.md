# Research: sources/linux/sound/soc/sof/intel/hda-common-ops.c

## Purpose
This file defines the baseline `snd_sof_dsp_ops` table for SKL and newer HDAudio SOF platforms. Generation-specific files copy this table and override callbacks for their IPC, firmware boot, debug, and power details.

## Important APIs/Data Structures
The key data structure is exported `sof_hda_common_ops`. It binds probe/remove, block and mailbox I/O, IPC mailbox/window helpers, machine selection and registration, debug dumping, PCM stream operations, firmware loading, extended manifest parsing, trace callbacks, IPC client registration, DAI driver arrays, PM callbacks, ALSA hardware flags, and Xtensa architecture ops.

## Control Flow
This file has no active runtime flow beyond static initialization. Runtime control enters through SOF core operation callbacks installed from this table. Platform-specific init functions copy the table with `memcpy()` and then adjust fields such as `irq_thread`, `send_msg`, `ipc_dump`, `set_power_state`, `run`, `post_fw_run`, `core_get`, debug maps, and DAI operations.

## Dependencies
The table depends on many HDA helper families: probe/remove, IPC, DAI, stream, machine selection, debug, firmware loading, tracing, telemetry/clients, and power management. It also references `skl_dai`, `SOF_SKL_NUM_DAIS`, `hda_is_chain_dma_supported`, and `sof_xtensa_arch_ops`.

## Integration Points
`sof_hda_common_ops` is the central integration point between SOF core and Intel HDA hardware support. Files such as `apl.c` and `cnl.c` use it as the default ops template for their platform descriptors.

## Risks
Because this table is copied into mutable global per-generation ops, adding a new required callback here may not be enough if generation files override related fields. A wrong default can affect many platforms. The table assumes HDA common object files are linked together by the Makefile.

## Test/Build Signals
Build coverage requires `CONFIG_SND_SOC_SOF_HDA_GENERIC` and HDA common support. Runtime signals include successful HDA probe, PCM operation callbacks firing, firmware loaded by raw loader, machine selection, trace initialization, and PM callbacks being invoked on suspend/resume.
