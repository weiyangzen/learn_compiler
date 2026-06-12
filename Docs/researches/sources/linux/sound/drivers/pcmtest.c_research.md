# Research: sources/linux/sound/drivers/pcmtest.c

## Purpose
This file implements a virtual ALSA PCM driver for testing and fuzzing PCM middle-layer behavior. It simulates playback and capture streams, fills capture buffers with random or pattern data, checks playback buffers against patterns, supports interleaved and non-interleaved access, exposes debugfs status/pattern controls, and injects selected callback errors or delays.

## Important APIs/data structures
- `struct pcmtst` holds ALSA PCM/card/platform-device pointers.
- `struct pcmtst_buf_iter` tracks simulated DMA position, period progress, per-tick byte counts, sample size, access mode, corruption status, and timer.
- `snd_pcmtst_hw` defines supported formats, rates, channels, periods, and buffer sizes.
- `struct pattern_buf patt_bufs[MAX_CHANNELS_NUM]` stores per-channel test patterns.
- PCM ops implement open, close, trigger, prepare, pointer, hw params/free, ioctl, and sync_stop.
- Debugfs entries include `pc_test`, `ioctl_test`, `fill_patternN`, and `fill_patternN_len`.

## Control flow
Module init allocates pattern buffers, creates debugfs files, registers a platform device, and registers a platform driver. Probe creates a managed ALSA card and the PCM device with eight playback and eight capture substreams. Open allocates a buffer iterator and timer. Prepare derives sample size, period size, interleaving mode, channel-block size, and bytes per timer tick. Trigger start resets iterator state and starts the timer; stop/pause suspends and deletes it. The timer callback checks playback data against per-channel patterns, fills capture data, or advances the pointer, emits period elapsed notifications, and reschedules itself with optional injected delay. Close shuts down the timer and stores the pass/fail result.

## Dependencies
The file depends on ALSA PCM/core APIs, platform devices, managed DMA buffers, timers, debugfs, random byte generation, delay/error injection through module parameters, and user-copy helpers for debugfs pattern files.

## Integration points
User space sees an ALSA card named `PCM-Test` with playback and capture substreams. Test harnesses can configure module parameters and debugfs patterns, monitor `pc_test`/`ioctl_test`, issue PCM RESET ioctls, and exercise interleaved/non-interleaved access paths.

## Risks
Pattern matching assumes patterns do not contain zero bytes because zero terminates checking for unwritten regions. Debugfs pattern writes silently crop beyond `MAX_PATTERN_LEN`; reads can return uninitialized tail bytes if length files are ignored. Timer callbacks access runtime DMA memory and global pattern state without extra locking, which is acceptable for a test driver but not a general hardware model. Error injection can mask unrelated failures if left enabled.

## Test/build signals
Build requires ALSA PCM, platform device support, DMA mapping, timers, and debugfs. Runtime signals include card registration, eight playback/capture substreams, timer-driven pointer movement, period elapsed callbacks, debugfs pass/fail updates, successful pattern replacement, RESET ioctl flagging, and injected callback errors returning configured codes.
