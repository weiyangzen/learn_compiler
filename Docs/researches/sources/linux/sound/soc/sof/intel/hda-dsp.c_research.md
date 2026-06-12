# Research: sources/linux/sound/soc/sof/intel/hda-dsp.c

## Purpose
This file implements broad HDA DSP control for Intel SOF platforms: interface capability reporting, DSP core power/reset/run, IPC interrupt enable/disable, D0/D0I3/D3 power transitions, suspend/resume/shutdown, SoundWire interrupt helpers, core reference handling, and debug dumps.

## Important APIs/Data Structures
Key exports include `hda_get_interface_mask`, `hda_is_chain_dma_supported`, `hda_dsp_core_stall_reset`, `hda_dsp_core_is_enabled`, `hda_dsp_core_run`, `hda_dsp_core_power_up`, `hda_dsp_enable_core`, `hda_dsp_core_reset_power_down`, IPC interrupt enable/disable, IPC3/IPC4 power-state setters, resume/runtime PM/suspend/shutdown helpers, `hda_dsp_core_get`, SoundWire helpers, `hda_dsp_disable_interrupts`, `hda_dsp_get_state`, and `hda_dsp_dump`. Static message-code tables decode ROM and firmware status values.

## Control Flow
Core control writes ADSPCS reset, stall, SPA, and CPA bits and polls for expected state. Power management moves between D0, D0I3, and lower-power states while coordinating trace behavior, codec/stream state, IPC PM gate messages, and controller/DSP gating. Resume and suspend paths layer common HDA controller state, firmware state, SoundWire wake processing, and DSP core operations. Debug dump paths collect ROM/FW state, extended ROM status, Xtensa oops data, and telemetry depending on flags.

## Dependencies
The file depends on HDA registers, HDA mlink and SoundWire helpers, SOF Xtensa debug structures, SOF IPC power management, telemetry, trace events, and chip descriptors returned by `get_chip_info()`.

## Integration Points
The HDA common ops table calls these functions for PM, debug, core management, chain-DMA decisions, and hardware parameters after resume. Platform chip descriptors provide hardware version, core masks, IPC registers, SoundWire bases, and callback hooks used throughout this file.

## Risks
This is a high-risk shared layer because small register-ordering errors can break many platforms. Core masks are restricted to host-managed cores; invalid masks silently become no-ops. D0I3 transitions depend on firmware IPC and stream state. SoundWire wake handling must be processed soon enough to avoid interrupt flooding. Debug dump paths read firmware-owned memory and must validate header sizes.

## Test/Build Signals
Runtime signals include successful core power-up/run/reset/power-down polling, suspend/resume and runtime PM without stuck ADSPCS bits, D0I3 entry work firing only when appropriate, SoundWire interrupt enable/check behavior, and useful ROM/FW state dumps after boot failures. Build signals include exported HDA common symbols resolving for platform files.
