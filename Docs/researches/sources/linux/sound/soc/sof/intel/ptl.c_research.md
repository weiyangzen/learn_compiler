# Research: sources/linux/sound/soc/sof/intel/ptl.c

## Purpose
This file defines Panther Lake and Wildcat Lake Intel SOF DSP descriptors and Panther Lake-specific microphone privacy handling. It extends Lunar Lake operations with PTL mic privacy configuration and IRQ processing.

## Important APIs/data structures
`sof_ptl_set_ops()` calls `sof_lnl_set_ops()` and then installs `intel_configure_mic_privacy` in `struct sof_ipc4_fw_data`. `sof_ptl_set_mic_privacy()` interprets `struct sof_ipc4_intel_mic_privacy_cap` using PTL bit macros and configures SoundWire mic privacy masks. `sof_ptl_check_mic_privacy_irq()`, `sof_ptl_process_mic_privacy()`, and `sof_ptl_mic_privacy_work()` handle change detection, deferred state read, and IPC4 state notification. `ptl_chip_info` and `wcl_chip_info` are `struct sof_intel_dsp_desc` descriptors for ACE 3.0 platforms.

## Control flow
Ops initialization starts by inheriting Lunar Lake behavior. When firmware reports mic privacy capability, PTL code checks that the feature is enabled and not forced, programs the SoundWire privacy mask, initializes work, and marks privacy support active. Later HDA/MLink interrupt handling calls the descriptor callbacks; PTL filters for alternate SoundWire element ID, schedules work, reads the new privacy state, and sends `sof_ipc4_mic_privacy_state_change()`.

## Dependencies
The file depends on HDA register and MLink helpers, IPC4 headers and private data, `mtl.h`, `lnl.h`, `ptl.h`, HDA IPC helpers, and SoundWire/MLink namespace imports. It reuses Meteor Lake and Lunar Lake callbacks for IPC, SoundWire, cold boot, power-down, and interrupt disable.

## Integration points
`ptl_chip_info` and `wcl_chip_info` are consumed by PCI descriptors outside this file. Their callback fields integrate Panther/Wildcat Lake with common HDA interrupt dispatch, SoundWire wake processing, IPC checking, core loading, and power management.

## Risks
Mic privacy logic is gated by both capability bits and the SoundWire element ID; mismatches can silently disable the feature. The deferred work assumes `hw_pdata` and `mic_privacy.work` lifetime remain valid until driver teardown. Panther Lake has five cores while Wildcat Lake has three; wrong descriptor selection affects core masks and power management.

## Test/build signals
Build signals include successful namespace imports for MTL, LNL, and HDA MLink symbols. Runtime signals include correct platform string (`ptl` or `wcl`), successful IPC4 boot, mic privacy capability parsing, SoundWire privacy IRQ detection, and emitted IPC4 mic privacy state changes.
