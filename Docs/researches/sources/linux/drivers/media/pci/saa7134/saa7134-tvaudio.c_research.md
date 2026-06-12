# Research: sources/linux/drivers/media/pci/saa7134/saa7134-tvaudio.c

## Purpose

`saa7134-tvaudio.c` controls analog TV/FM audio for saa7134-family chips. It configures audio carriers, stereo/NICAM modes, mute/input routing, volume, I2S output for MPEG encoders, and sound-standard scanning threads for older SAA7134 and newer SAA7133/SAA7135 DSP-based devices.

## Important APIs/Data Structures

- Module parameters are `audio_debug`, `audio_ddep`, `audio_clock_override`, and `audio_clock_tweak`.
- `mainscan[]` lists main audio carrier candidates by video standard.
- `tvaudio[]` lists supported audio norms, carriers, and demodulation modes.
- Carrier/mode helpers include `tvaudio_carr2reg()`, `tvaudio_setcarrier()`, `tvaudio_setmode()`, `tvaudio_checkcarrier()`, `tvaudio_getstereo()`, and `tvaudio_setstereo()`.
- Mute/input paths are split between `mute_input_7134()` and `mute_input_7133()`.
- DSP access helpers include `saa_dsp_writel()` plus status wait/reset helpers.
- External entry points include `saa7134_enable_i2s()`, `saa7134_tvaudio_rx2mode()`, `saa7134_tvaudio_setmute()`, `saa7134_tvaudio_setinput()`, `saa7134_tvaudio_setvolume()`, `saa7134_tvaudio_getstereo()`, `saa7134_tvaudio_init()`, `saa7134_tvaudio_init2()`, `saa7134_tvaudio_close()`, `saa7134_tvaudio_fini()`, and `saa7134_tvaudio_do_scan()`.

## Control Flow

Late hardware init calls `saa7134_tvaudio_init2()`, which selects a scanning thread by PCI device ID, initializes audio registers, starts the thread, and enables I2S if needed. For SAA7134, `tvaudio_thread()` sleeps until a scan request, mutes or automutes as appropriate, scans candidate main carriers using level readouts, chooses a carrier or fallback, searches exact audio norms/subcarriers, programs demodulation, and periodically updates stereo mode. For SAA7133/SAA7135, `tvaudio_thread_ddep()` programs DSP standard-detection masks, handles radio and override cases, waits for detection, and logs DSP status.

Input changes call `saa7134_tvaudio_setinput()`, which updates internal analog muxes, optional external GPIO muxes, and I2S routing. Mute and volume controls write chip-specific registers. Scan requests through `saa7134_tvaudio_do_scan()` either skip scanning for line inputs, wake the scan thread for TV audio, or unmute directly when no thread exists.

## Dependencies

The file depends on saa7134 board/input metadata, register definitions, PCI device IDs, V4L2 standard/tuner constants, kernel kthreads/freezer, delay/scheduling helpers, GPIO tracking from core, and I2S/MPEG board classification. It exports DSP write and mute helpers for other saa7134 components.

## Integration Points

- Core late init starts TV audio after video init and before IRQ enable.
- Core resume reinitializes TV audio, mute, volume, I2S, and scan state.
- Video/tuner/input controls call setinput, setmute, setvolume, getstereo, and do-scan paths.
- Empress/MPEG support relies on `saa7134_enable_i2s()` and audio mute behavior for encoded audio.
- External audio muxes are selected through board GPIO masks and `saa7134_track_gpio()`.

## Risks

- Audio standard scanning is asynchronous and stateful; scan generation counters must avoid stale results after channel or input changes.
- Hardware timing is based on fixed sleeps and level thresholds, which can be fragile across tuners and weak signals.
- DSP wait loops return errors but many higher-level paths only log or continue.
- GPIO external mux writes can affect board-specific non-audio functions if board metadata is wrong.
- `audio_clock_tweak` and `audio_clock_override` can intentionally move clock programming outside nominal board defaults, which is useful but risky.

## Test/Build Signals

- Build should cover SAA7134 and SAA7133/SAA7135 paths, including exported symbols.
- Runtime validation should test TV mono/stereo/NICAM, FM radio, line inputs, mute/unmute, volume, stereo-mode control, and channel changes that trigger rescans.
- MPEG boards should verify I2S audio reaches the encoder after input changes and resume.
- Debug logs at `audio_debug` levels should show carrier scan decisions and DSP status without repeated timeouts.
