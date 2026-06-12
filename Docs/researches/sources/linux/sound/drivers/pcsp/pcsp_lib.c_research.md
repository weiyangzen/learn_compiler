# Research: sources/linux/sound/drivers/pcsp/pcsp_lib.c

## Purpose
This file implements ALSA PCM playback over the PC speaker. It uses an hrtimer to convert mono PCM samples into PIT channel 2 pulse widths, advances ALSA playback pointers, and reports period elapsed events through a workqueue.

## Important APIs/data structures
- Module parameter `nforce_wa` enables an alternate chipset workaround path.
- `pcsp_do_timer()` is the hrtimer callback.
- `pcsp_timer_update()` writes speaker/PIT state for the current sample and returns the next timer interval.
- `pcsp_pointer_update()` advances playback and period pointers and queues period elapsed work.
- `pcsp_sync_stop()` stops playback, cancels the hrtimer, and flushes period work.
- PCM ops implement open, close, hw_params, hw_free, prepare, trigger, and pointer.
- `snd_pcsp_playback` defines a mono, fixed-rate, mmap-capable playback hardware profile.

## Control flow
PCM open checks the timer is inactive, installs hardware constraints, and stores the active playback substream. Prepare stops any active playback, resets pointers, and records sample byte width/sign. Trigger start/resume programs PIT mode, captures port `0x61`, marks the timer active, and starts the hrtimer. Each hrtimer tick writes a pulse value derived from the current sample, optionally uses a half-cycle workaround, advances the ALSA pointer on full sample ticks, queues period elapsed work when periods pass, and forwards the hrtimer. Stop/suspend clears active state and restores PIT/speaker control. Close and hw_free call `pcsp_sync_stop()`.

## Dependencies
The file depends on ALSA PCM APIs, hrtimers, high-priority system workqueue, atomic state, spinlocks, raw PIT/port I/O, `i8253_lock`, and timing macros from `pcsp.h`.

## Integration points
`pcsp.c` calls `snd_pcsp_new_pcm()` unless `nopcm` mode is active. The input beep path checks `pcsp_chip.timer_active` to avoid conflicting with PCM playback. Mixer controls from `pcsp_mixer.c` influence `chip->enable` and treble/PC speaker flags consumed here.

## Risks
This is timing-sensitive and depends on hrtimer resolution, PIT programming, and low-latency callbacks. Period elapsed is deferred to workqueue to avoid IRQ-context problems, which can introduce scheduling latency. Only mono playback is supported. The NForce workaround intentionally changes timing and warns of poor sound quality.

## Test/build signals
Runtime signals include PCM device `pcsp`, fixed sample rate `PCSP_DEFAULT_SRATE`, successful mmap/interleaved playback open, hrtimer start/stop on trigger, pointer movement, period elapsed work firing, speaker silence after sync stop, and no input beeps while PCM timer is active.
