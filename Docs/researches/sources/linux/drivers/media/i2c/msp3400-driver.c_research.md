# Research: sources/linux/drivers/media/i2c/msp3400-driver.c

## Purpose
`msp3400-driver.c` is the main V4L2 I2C driver for the MSP34xx TV sound processor family. It provides low-level I2C access to the demodulator and DSP units, manages SCART/audio routing, exposes audio controls and tuner/audio subdev operations, detects chip capabilities from revision registers, starts the appropriate audio-detection kernel thread, and handles suspend/resume and removal.

## Important APIs/Data Structures
- `struct msp_state` is defined in `msp3400-driver.h` and stores revision/capability flags, selected standard/mode, routing, control pointers, media pads, and kthread/waitqueue state.
- Module parameters configure operation mode, debug logging, one-shot stereo monitoring, AM sound override, standard override, Dolby handling, and stereo threshold.
- `msp_read_dem()`, `msp_read_dsp()`, `msp_write_dem()`, and `msp_write_dsp()` are exported-to-sibling helpers over the MSP demodulator/DSP subaddresses.
- `msp_set_scart()`, `msp_update_volume()`, and `msp_sleep()` are shared with `msp3400-kthreads.c`.
- Subdev operation tables implement core status, video standard query/set, tuner frequency/radio/audio mode operations, and audio routing/I2S clock configuration.

## Control Flow
Probe resets the chip, allocates state, initializes the V4L2 I2C subdev, optionally sets up media-controller audio pads, initializes default standard/routing/audio state, reads revision registers, derives an `ident` and feature flags from family/product/revision bits, chooses operation mode, creates audio controls, and starts one of `msp3400c_thread`, `msp3410d_thread`, or `msp34xxg_thread` depending on mode.

Low-level I2C reads and writes retry three times with short sleeps. On repeated failure, they reset the chip and report `-1`, causing audio state to be lost until higher-level paths reprogram it.

V4L2 control handling writes volume, mute, bass, treble, loudness, and balance values to DSP registers. Volume and mute are clustered so scan-in-progress can force effective mute. Routing updates SCART input/output selection, derives external-vs-tuner mode, adjusts tuner input bits in the demodulator, applies audio mode, and wakes the detection thread.

Remove unregisters the subdev, stops the kthread by setting `restart` and calling `kthread_stop()`, resets the chip, and frees controls.

## Dependencies
- Linux I2C transfer/master-send APIs, kthread/freezer wait handling, module parameters, and optional PM sleep callbacks.
- V4L2 subdev, tuner, audio, control, media-controller, and `media/drv-intf/msp3400.h` routing constants.
- Tight compile-time coupling with `msp3400-driver.h` and runtime coupling with `msp3400-kthreads.c`.

## Integration Points
- I2C device id and driver name: `msp3400`.
- Registers a V4L2 I2C subdev with core/video/tuner/audio operation tables.
- Optional media-controller entity function is `MEDIA_ENT_F_IF_AUD_DECODER` with one audio sink and one audio source pad.
- Provides shared functions consumed by `msp3400-kthreads.c` for register I/O, sleep/restart coordination, SCART routing, and volume updates.

## Risks
- Several helper functions use `-1` as the I2C error sentinel rather than normal negative errno values, so callers must not treat all negative values uniformly.
- Kthread state is controlled by `restart`, `watch_stereo`, and waitqueue wakeups with limited locking; races are mitigated by simple state flags but not serialized in a single mutex.
- `msp_set_scart()` indexes `scart_names[in]` after the range check branch; invalid `in` values would still be used in the debug message.
- Reset-on-I2C-error can abruptly silence audio and depends on subsequent thread/control paths to restore configuration.
- Feature flags are inferred from revision/product encoding; new variants can be misclassified if the encoding differs.

## Test/Build Signals
- Compile signal is `module_i2c_driver(msp_driver)` plus sibling linkage to kthread functions declared in the header.
- Probe validation includes reset success, revision register reads, control handler setup, optional media pad init, and kthread creation warning path.
- Runtime validation should cover control writes, routing changes, radio/frequency/standard changes waking the thread, suspend reset/resume wake, and clean kthread shutdown on remove.
