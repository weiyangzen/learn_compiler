# Research: sources/linux/drivers/media/i2c/cx25840/cx25840-audio.c

## Purpose
This file owns audio clocking, audio path setup, and audio-related V4L2 controls for the CX25840 driver family. It programs PLL/SRC registers for supported sample rates, switches between serial and demodulated audio paths, and maps V4L2 volume, balance, bass, and treble controls to chip registers.

## Important APIs and Data Structures
The exported APIs are `cx25840_audio_set_path()`, `cx25840_s_clock_freq()`, and `cx25840_audio_ctrl_ops`. Internally, `cx25840_set_audclk_freq()`, `cx23885_set_audclk_freq()`, and `cx231xx_set_audclk_freq()` provide chip-family-specific programming for 32000, 44100, and 48000 Hz. `set_volume()` and `set_balance()` convert V4L2 control values to CX25840 path registers.

The file relies on `struct cx25840_state` from `cx25840-core.h`, especially `aud_input`, `audclk_freq`, `volume`, and `mute`, plus model helpers such as `is_cx2583x()`, `is_cx2388x()`, and `is_cx231xx()`.

## Control Flow
`cx25840_audio_set_path()` mutes and soft-resets the audio block for most chips, programs either serial input or analogue demod path registers, calls the sample-rate setup helper, restarts the microcontroller for tuner-style audio, and deasserts reset. `cx25840_s_clock_freq()` wraps a clock-rate change with reset/mute sequencing, then delegates to `set_audclk_freq()`.

V4L2 audio control callbacks enter through `cx25840_audio_s_ctrl()`. Volume honors the mute cluster by writing zero volume when muted; bass and treble scale the 16-bit V4L2 range into six-bit register values; balance splits left/right attenuation through register `0x8d5`.

## Dependencies
The file depends on V4L2 common definitions, I2C, the public CX25840 driver interface header, and the internal core header. It depends heavily on the low-level register helpers exported by `cx25840-core.c`.

## Integration Points
Core routing code calls `cx25840_audio_set_path()` after changing audio or video input. The V4L2 audio ops in `cx25840-core.c` expose `cx25840_s_clock_freq()`, and core probe attaches `cx25840_audio_ctrl_ops` to audio controls for non-CX2583x devices. Firmware/microcontroller behavior is indirectly coupled through register `0x803`, where this file starts or stops audio autodetection.

## Risks
The PLL and SRC tables are hard-coded and include comments noting reference-frequency mismatches and unsupported values for some chip families. Several cx23885 paths intentionally do not program unknown register values but still update `state->audclk_freq`, which can hide lack of hardware support. Register writes are not checked individually, so I2C failures can leave the audio block partially reset or muted.

## Test and Build Signals
Build signal is successful linkage with `cx25840-core.o` and availability of `cx25840_audio_ctrl_ops`. Runtime signals include accepted sample rates of 32000, 44100, and 48000 Hz, rejection of other rates with `-EINVAL`, audible audio on serial and tuner inputs, and V4L2 controls visibly changing volume, balance, bass, and treble.
