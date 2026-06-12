# Research: sources/linux/sound/soc/sof/intel/hda-ctrl.c

## Purpose
This file implements HDaudio controller control helpers for SOF HDA platforms. It resets the controller, discovers capability blocks, controls processing-pipe and interrupt enable bits, manages clock/power gating, initializes the chip, and stops it cleanly.

## Important APIs/Data Structures
Public APIs include `hda_dsp_ctrl_link_reset`, `hda_dsp_ctrl_get_caps`, `hda_dsp_ctrl_ppcap_enable`, `hda_dsp_ctrl_ppcap_int_enable`, `hda_dsp_ctrl_clock_power_gating`, `hda_dsp_ctrl_init_chip`, and `hda_dsp_ctrl_stop_chip`. Important bus fields populated by capability discovery include `ppcap`, `spbcap`, `drsmcap`, `gtscap`, and `mlcap`.

## Control Flow
Capability discovery performs a controller reset cycle, walks the linked capability list from `SOF_HDA_LLCH`, and records remapped capability addresses. Chip initialization enables codec wake, disables misc clock gating, resets and releases the controller, accepts unsolicited responses, optionally detects codecs, clears stream and wake/interrupt status, initializes command I/O, enables controller/global interrupts, programs position buffers, resets multi-link LOSIDV, and marks `bus->chip_init`. Stop reverses the interrupt, stream, wake, RIRB, command I/O, and position-buffer setup.

## Dependencies
The file depends on HDA register definitions, HDA component/multi-link helpers, SOF PCI update helpers, codec helper exports, and HDA bus conversion helpers.

## Integration Points
HDA probe and PM paths call these helpers to put the controller into a usable state before codec probing, stream creation, and DSP firmware boot. Capability BARs populated here are used by debugfs, stream, SPIB, DRSM, and SoundWire-related code.

## Risks
Controller reset polling uses timeouts and register state; failures leave probe unable to continue. Capability-list parsing must avoid invalid reads and excessive loops. Clock/power gating interacts with `hda->l1_disabled`, so L1 state must be preserved. Stop must be idempotent because it checks `bus->chip_init`.

## Test/Build Signals
Runtime signals include successful GCTL reset/ready transitions, capability discovery logs for PP/SPIB/DRSM/GTS/ML blocks, command I/O initialization, valid position buffer programming, and clean stop without stuck interrupts. Build signals include namespace imports for HDA mlink and audio codec helpers.
