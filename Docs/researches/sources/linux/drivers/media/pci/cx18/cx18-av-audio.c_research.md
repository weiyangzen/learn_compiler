# Research: sources/linux/drivers/media/pci/cx18/cx18-av-audio.c

## Purpose
Programs the CX23418 A/V decoder audio path, audio PLL/sample-clock settings, mute/path behavior, and V4L2 audio controls.

## Important APIs/Data Structures
Exports `cx18_av_audio_set_path`, `cx18_av_s_clock_freq`, and `cx18_av_audio_ctrl_ops`. Internal helpers include `set_audclk_freq`, `set_volume`, `set_bass`, `set_treble`, `set_balance`, and `set_mute`. It uses `struct cx18_av_state` fields `aud_input` and `audclk_freq`.

## Control Flow
`set_audclk_freq` accepts only 32, 44.1, or 48 kHz and writes PLL/SRC/count registers with different parameter sets for serial versus analog-demod audio inputs. `cx18_av_audio_set_path` stops the audio microcontroller, asserts reset, mutes, selects serial or analog path registers, programs the clock, deasserts reset, and restarts the microcontroller for tuner-style audio. `cx18_av_s_clock_freq` safely retunes the clock around reset/mute. Control callbacks translate V4L2 volume, bass, treble, balance, and mute values into decoder registers.

## Dependencies
Depends on low-level `cx18_av_write`, `cx18_av_write4`, `cx18_av_read`, and bit update helpers from `cx18-av-core.c`, plus V4L2 control APIs and CX18 audio input enum values.

## Integration Points
Called from `set_input` in `cx18-av-core.c` after routing changes and from subdev audio ops through `s_clock_freq`. Control ops are registered in `cx18_av_probe`.

## Risks
The register sequences are clock- and input-type-specific magic values; changing them can break A/V sync. Mute behavior differs when the audio microcontroller is running, and it may undo mute register writes. Unsupported sample rates return `-EINVAL`.

## Test/Build Signals
Runtime tests should switch among 32/44.1/48 kHz where supported, verify tuner and serial inputs, validate V4L2 audio controls, and watch for audio/video sync regressions.
