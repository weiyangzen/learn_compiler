# Research: sources/linux/sound/soc/sof/intel/hda-dai.c

## Purpose
This file provides DAI-level operations and DAI driver definitions for SKL and newer HDA SOF platforms. It bridges ASoC DAI callbacks to widget DMA ops, topology DAI configuration, SoundWire helpers, NHLT handling, and common DAI arrays.

## Important APIs/Data Structures
Exports include `hda_dai_config`, `sdw_hda_dai_hw_params`, `sdw_hda_dai_hw_free`, `sdw_hda_dai_trigger`, `hda_set_dai_drv_ops`, `hda_ops_free`, `skl_dai`, and `hda_dsp_dais_suspend`. Important operation tables include `hda_dai_ops`, `ssp_dai_ops`, and `dmic_dai_ops`. The `skl_dai` array defines SSP, DMIC, loopback, iDisp, analog, and digital CPU DAIs depending on codec support.

## Control Flow
`hda_dai_config()` delegates configuration to IPC topology ops when available. HDA link callbacks retrieve widget DMA ops, assign or reuse link streams during hw_params, program link stream IDs and formats, configure topology DAI data, trigger link DMA and IPC-specific transitions, and release resources during hw_free. `hda_set_dai_drv_ops()` scans DAI names to attach HDA, SSP, and DMIC ops, then initializes NHLT for IPC4 unless topology NHLT override is requested.

## Dependencies
The file depends on HDA extended streams, HDA mlink helpers, ASoC DAI/DAPM widgets, Intel NHLT support, SOF IPC3/IPC4 topology operations, and widget DMA operation selection from `hda-dai-ops.c`.

## Integration Points
`sof_hda_common_ops` uses `skl_dai` as its DAI driver list. Platform-specific ops init functions call `hda_set_dai_drv_ops()` after copying common ops. SoundWire machine paths can call the exported SoundWire DAI wrappers. Suspend uses `hda_dsp_dais_suspend()` to force cleanup for paused streams that do not receive a normal trigger.

## Risks
DAI op assignment is name-based for HDA codec and SSP/DMIC entries, so DAI name changes must be synchronized. Missing topology widgets are guarded but cause operation failure. NHLT ownership differs when topology-provided NHLT is enabled, so `hda_ops_free()` must mirror initialization. Suspend during pause is a known corner case handled explicitly.

## Test/Build Signals
Runtime signals include DAI hw_params configuring link streams, topology DAI config IPCs succeeding, SoundWire wrappers returning cleanly, NHLT initialized/freed in IPC4 mode, and no leaked link streams after suspend or hw_free. Build signals include successful export of `skl_dai` and DAI helper symbols in HDA common.
