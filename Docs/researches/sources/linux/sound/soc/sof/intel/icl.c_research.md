# Research: sources/linux/sound/soc/sof/intel/icl.c

## Purpose
This file defines Ice Lake-specific SOF HDA DSP operations and chip descriptor data. It adapts the generic HDA common ops for ICL, configures IPC3 or IPC4 doorbells, handles ICL post-firmware SoundWire/IMR behavior, and implements an ICL-specific core-stall path.

## Important APIs and Data Structures
- `sof_icl_ops` is the global `snd_sof_dsp_ops` instance populated by `sof_icl_ops_init()`.
- `icl_dsp_debugfs` exposes HDA, PP, and DSP register windows through debugfs.
- `icl_dsp_core_stall()` writes `ADSPCS.CSTALL` for host-managed cores.
- `icl_dsp_post_fw_run()` starts SoundWire on first boot, enables IMR boot support, powers/stalls HPRO core 3 when needed, and restores clock/power gating.
- `icl_chip_info` describes cores, IPC registers, SoundWire bases, boot callbacks, and CAVS 2.0 identity.

## Control Flow
Ops initialization copies `sof_hda_common_ops`, sets shutdown, then selects IPC3 or IPC4-specific IRQ thread, send-message, dump, and power-state callbacks. IPC4 initialization allocates `sof_ipc4_fw_data`, sets manifest offset, mtrace type, and external library loader. The function then installs debugfs maps, post-firmware callback, firmware boot callback, stall callback, core-get callback, and DAI driver ops.

## Dependencies
The file depends on common HDA ops and boot helpers, CNL IPC3/IPC4 helpers, SOF IPC4 private state, SOF audio DAI setup, and HDA register definitions. It references SoundWire helpers via descriptor callbacks declared in `hda.h`.

## Integration Points
`pci-icl.c` points ICL PCI IDs to `icl_chip_info`, `sof_icl_ops`, and `sof_icl_ops_init()`. Generic HDA probe uses the chip descriptor for core count, SoundWire support, IPC registers, and power-down behavior. Firmware boot uses `hda_dsp_cl_boot_firmware_iccmax()` and `cl_dsp_init`.

## Risks
The global `sof_icl_ops` is mutated at initialization, so concurrent initialization assumptions should remain module-scoped. IPC3 and IPC4 paths allocate and configure different private state; missing cleanup is delegated to `hda_ops_free`. HPRO core 3 power/stall handling depends on `clk_config_lpro`; incorrect refcount updates could affect later power management.

## Test and Build Signals
Build coverage requires both IPC3 and IPC4 branches. Runtime signals include ICL debugfs entries, successful SoundWire startup, IMR boot flag creation, core 3 power-up/stall logs when HPRO is active, and firmware boot through ICCMAX code loading.
