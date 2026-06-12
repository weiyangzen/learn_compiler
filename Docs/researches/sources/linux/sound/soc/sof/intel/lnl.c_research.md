# Research: sources/linux/sound/soc/sof/intel/lnl.c

## Purpose
This file adapts Meteor Lake-style SOF HDA ops for Lunar Lake. It enables HDaudio multi-link offload for DMIC and SSP, adjusts probe/remove/resume paths to toggle that offload, supplies Lunar Lake SoundWire IRQ/wake checks, and declares the Lunar Lake chip descriptor.

## Important APIs and Data Structures
- `sof_lnl_set_ops()` starts from `sof_mtl_set_ops()` and overrides probe/remove, post-firmware, and resume callbacks.
- `hdac_bus_offload_dmic_ssp()` enables or disables EML offload for Intel SSP and DMIC alternate links.
- `lnl_dsp_check_sdw_irq()` checks the SoundWire EML interrupt bit.
- `lnl_dsp_disable_interrupts()` combines MTL IPC interrupt disable with generic MTL interrupt disable.
- `lnl_sdw_check_wakeen_irq()` filters HDA `STATESTS` wake bits for SoundWire device-number range.
- `lnl_chip_info` describes ACE2.0 cores, IPC registers, ROM status, SoundWire callbacks, and platform name.

## Control Flow
Lunar Lake probe calls the generic `hda_dsp_probe()` then enables DMIC/SSP offload. Remove disables offload before generic HDA remove. Resume and runtime-resume call generic HDA resume paths, then re-enable offload. Post-firmware run only enables IMR boot support and a debugfs `skip_imr_boot` switch on first boot, relying on inherited MTL/ACE paths for most boot behavior.

## Dependencies
The file depends on MTL ops and interrupt helpers, HDA multi-link offload helpers, HDA common lifecycle functions, SoundWire wake constants, and LNL/MTL register definitions. It imports `SND_SOC_SOF_INTEL_MTL` and `SND_SOC_SOF_HDA_MLINK`.

## Integration Points
`pci-lnl.c` uses `sof_lnl_set_ops()` and `lnl_chip_info`. NVL also reuses LNL IRQ/wake/disable callbacks through its chip descriptors. Generic HDA SoundWire probing calls descriptor callbacks from `lnl_chip_info`.

## Risks
Offload toggling assumes SSP and DMIC alternate links were enumerated by HDA multi-link setup; missing links propagate errors on probe/resume. Remove logs but proceeds if offload disable fails. Wake detection uses global HDA state bits, so the link-specific handling must remain in the SoundWire processing path.

## Test and Build Signals
Runtime validation should cover probe/remove/resume/runtime-resume with DMIC/SSP offload-capable firmware, SoundWire interrupt detection through EML, wake from low power, and IMR boot toggling. Build coverage requires MTL and HDA multi-link symbols.
