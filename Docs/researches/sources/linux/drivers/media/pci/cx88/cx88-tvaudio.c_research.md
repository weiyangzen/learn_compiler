# Research: sources/linux/drivers/media/pci/cx88/cx88-tvaudio.c

## Purpose
`cx88-tvaudio.c` programs the cx2388x internal analog TV/radio audio DSP for BTSC, NICAM, A2, EIAJ, FM radio, and I2S ADC modes. It also tracks stereo/SAP state and runs a polling thread for software stereo detection on modes where hardware autodetection is insufficient.

## Important APIs/Data Structures
- Exported functions are `cx88_set_tvaudio()`, `cx88_newstation()`, `cx88_get_stereo()`, `cx88_set_stereo()`, and `cx88_audio_thread()`.
- `struct rlist` is a register/value list consumed by `set_audio_registers()`.
- `aud_ctl_names[]` maps `AUD_CTL` low-bit mode values to debug names.
- Module parameters `audio_debug`, `always_analog`, and `radio_deemphasis` affect logging, output routing, and FM deemphasis.
- `core->tvaudio`, `audiomode_manual`, `audiomode_current`, `use_nicam`, `last_change`, and shadow audio controls are the main shared state.

## Control Flow
Audio setup uses `set_audio_start()` to mute and reset the DSP, a standard-specific function to write register tables, and `set_audio_finish()` to restart audio DMA, configure I2S/Blackbird pass-through when needed, enable DAC output when requested, release reset, and restore volume. `cx88_set_tvaudio()` selects the standard path from `core->tvaudio`; for BG/DK/M/I/L it primes A2, tries NICAM, and falls back to mono if NICAM is not detected. `cx88_get_stereo()` reads `AUD_STATUS`, updates tuner capabilities/subchannels, and calls `cx88_dsp_detect_stereo_sap()` for supported non-NICAM modes. `cx88_set_stereo()` applies manual or automatic mode choices to the relevant audio standard. `cx88_audio_thread()` wakes once per second, skips hardware-autodetect standards, and auto-switches mono/stereo for applicable A2-like modes unless a manual choice is active.

## Dependencies
The file depends on `cx88.h` register access, audio constants from `cx88-reg.h`, audio DMA helpers from core/ALSA-related code, V4L2 tuner mode definitions, kernel kthread/freezer APIs, and the DSP helper `cx88_dsp_detect_stereo_sap()`.

## Integration Points
`cx88-video.c` calls `cx88_set_tvaudio()` when selecting inputs, radio mode, and after frequency changes; it starts `cx88_audio_thread()` for tuner boards. V4L2 tuner ioctls call `cx88_get_stereo()` and `cx88_set_stereo()`. Blackbird MPEG audio pass-through depends on `core->board.mpeg & CX88_MPEG_BLACKBIRD` inside `set_audio_finish()`.

## Risks
The register tables are hardware-tuned and difficult to validate by inspection. NICAM detection is timing-sensitive and may choose a wrong fallback on weak signals. `always_analog` changes output routing globally. The audio thread reads and writes shared core audio mode state periodically, so callers must preserve the intended manual-mode semantics. I2S ADC handling depends on correct board `i2sinputcntl` data.

## Test/Build Signals
Compile coverage comes with cx88 video/audio support. Runtime validation requires analog TV audio for each supported norm, radio audio with correct deemphasis, stereo/SAP reporting through `VIDIOC_G_TUNER`, manual audio mode changes through `VIDIOC_S_TUNER`, and absence of buzz/regression after DMA restart. Debug output from `audio_debug=1` can show `AUD_STATUS` and chosen control modes.
