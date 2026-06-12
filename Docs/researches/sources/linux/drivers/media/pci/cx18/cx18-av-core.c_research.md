# Research: sources/linux/drivers/media/pci/cx18/cx18-av-core.c

## Purpose
Implements the internal CX23418 A/V decoder V4L2 subdevice: low-level register access, initialization, standard setup, input routing, tuner/audio/video/pad operations, status logging, and subdev registration.

## Important APIs/Data Structures
Exports register helpers `cx18_av_write`, `cx18_av_write_expect`, `cx18_av_write4`, `cx18_av_write4_expect`, `cx18_av_write4_noretry`, `cx18_av_read`, `cx18_av_read4`, `cx18_av_and_or`, `cx18_av_and_or4`, plus `cx18_av_std_setup` and `cx18_av_probe`. Static subdev ops include core, tuner, audio, video, VBI, and pad operations. `struct cx18_av_state` stores revision, current inputs, standard, audio clock/mode, controls, and VBI timing offsets.

## Control Flow
Low-level helpers translate decoder offsets to the `0xc40000` register window. Probe reads chip revision, initializes default state, creates V4L2 controls, initializes the subdev ops, registers it, and runs basic AV init. Firmware load lazily calls full initialization. Initialization loads firmware, stops the 8051, toggles sleep/DLL/reset paths, configures AFE/PLL/output/VBI defaults, sets default controls, and prepares the audio path. Standard setup computes NTSC/PAL/SECAM timing/filter/subcarrier parameters and writes decoder timing registers. Routing validates composite/S-video/component and audio inputs, programs AFE mux/ADC mode, calls audio path setup, and restarts detection. Subdev ops handle tuner state, standard changes, radio mode, video controls, scaling format, stream enable, log status, and optional debug registers.

## Dependencies
Depends on cx18 core I/O and card headers, cx18 A/V firmware and VBI helpers declared elsewhere, V4L2 subdev/control APIs, and register constants from cx18 headers. It also uses `cx18_av_audio_ctrl_ops` and `cx18_av_s_clock_freq` from `cx18-av-audio.c`.

## Integration Points
The main cx18 driver calls `cx18_av_probe` to register this subdevice under the card V4L2 device. Other cx18 code routes through V4L2 subdev calls for video/audio standard, stream, tuner, controls, and VBI operations.

## Risks
The inspected file contains duplicated local declarations (`u8 v;` in `input_change` and `int vid_input` in `log_video_status`), which would be compile errors unless this repository stores intentionally broken source. Many register values are hardware-specific and tightly coupled to analog TV standards. Format scaling rejects out-of-range sizes and assumes `MEDIA_BUS_FMT_FIXED`.

## Test/Build Signals
Build should catch duplicate declarations and missing VBI/firmware symbols. Runtime validation includes subdev registration, firmware load, standard/input switching, tuner audio mode reporting, V4L2 controls, scaler format operations, stream enable/disable, and meaningful log status for video/audio detection.
