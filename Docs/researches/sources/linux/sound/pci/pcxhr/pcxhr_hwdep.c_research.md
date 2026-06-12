# Research: sources/linux/sound/pci/pcxhr/pcxhr_hwdep.c

## Purpose

This file manages PCXHR firmware loading and post-firmware hardware setup. It requests the correct firmware files, loads each stage through core helpers, initializes the DSP-reported board capabilities, allocates and starts DSP pipes, creates PCM and mixer devices, and resets/mutes hardware during teardown.

## Important APIs/Data Structures

- `pcxhr_setup_firmware()` is the exported firmware-loader entry point called from PCI probe.
- `pcxhr_reset_board()` is the exported teardown/reset path used when firmware had been loaded.
- `pcxhr_init_board()` validates DSP-supported physical IO and stream resources, sends the DSP version/granularity command, stores `mgr->dsp_version`, and dispatches to `pcxhr_sub_init()` or `hr222_sub_init()`.
- `pcxhr_dsp_allocate_pipe()`, `pcxhr_config_pipes()`, and `pcxhr_start_pipes()` define DSP playback/capture pipe resources and attach them to per-chip streams.
- `pcxhr_dsp_load()` sequences stage-specific loader behavior and performs final ALSA device creation after the main DSP image.

## Control Flow

`pcxhr_setup_firmware()` selects a five-file firmware set from `mgr->fw_file_set`, skips NULL entries, requests each `pcxhr/...` file, calls `pcxhr_dsp_load()` with the stage index, releases the firmware, and records the loaded bit. Xilinx internal/communication stages reset and load FPGA images. DSP EEPROM, boot, and main stages reset/load via core helpers. After main DSP load, the driver initializes the board, configures pipes, creates PCM devices for every logical card, creates the mixer once, registers cards, starts all pipes, and reports setup success.

Board initialization enables DSP interrupts, sends `CMD_SUPPORTED` and `CMD_VERSION`, checks that the DSP supports the expected physical IO and stream counts, then performs generic or HR222-specific hardware setup. Generic setup reads option status to detect analog daughter boards, unmutes inputs, and unmutes outputs through RMH IO commands.

## Dependencies

This file depends on `pcxhr.h` for manager/chip/pipe state, `pcxhr_core.h` for firmware and RMH primitives, `pcxhr_mixer.h` for mixer creation, and `pcxhr_mix22.h` for HR222 initialization. It uses Linux firmware loading and ALSA card APIs.

## Integration Points

PCI probe in `pcxhr.c` calls `pcxhr_setup_firmware()` after base cards and DMA hostport allocation. Final device creation calls back into `pcxhr_create_pcm()` from `pcxhr.c` and `pcxhr_create_mixer()` from `pcxhr_mixer.c`. The core file supplies all hardware-level load and pipe state operations. `MODULE_FIRMWARE()` entries declare the runtime firmware dependencies to userspace packaging.

## Risks

Firmware set selection must match board parameters or the DSP may fail to boot or expose mismatched resources. The setup sequence registers cards before and after adding devices, so ordering regressions can affect userspace visibility. Pipe allocation assumes audio pin numbering based on card index and mono/stereo capture mode. Reset only partially preserves `mgr->dsp_loaded` when the communication Xilinx was loaded, so teardown state transitions are delicate.

## Test/Build Signals

Build should include all firmware declarations without unresolved loader symbols. Runtime probe should show all requested firmware files present, DSP version logged, supported resource checks passing, PCM and mixer devices appearing after main firmware, all pipes starting successfully, and no reset/mute errors during driver removal.
