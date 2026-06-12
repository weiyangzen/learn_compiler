# Research: sources/linux/sound/core/pcm_timer.c

## Purpose

`pcm_timer.c` implements ALSA PCM timer support. It creates one slave timer per PCM substream, calculates timer resolution from runtime rate and period size, tracks timer running state, and tears the timer down when the substream is released.

## Important APIs/Data Structures

- `snd_pcm_timer_resolution_change()` computes `runtime->timer_resolution` in nanoseconds from `runtime->rate` and `runtime->period_size`, using `gcd()` reduction and overflow avoidance.
- `snd_pcm_timer_resolution()` is the timer hardware callback that returns the current runtime timer resolution.
- `snd_pcm_timer_start()` and `snd_pcm_timer_stop()` set `substream->timer_running`.
- `snd_pcm_timer` is a `struct snd_timer_hardware` with `SNDRV_TIMER_HW_AUTO | SNDRV_TIMER_HW_SLAVE`, one tick, dynamic resolution callback, and start/stop callbacks.
- `snd_pcm_timer_init()` allocates, names, configures, registers, and attaches a timer to the substream.
- `snd_pcm_timer_done()` frees an attached timer.
- `snd_pcm_timer_free()` clears `substream->timer` when the timer device is freed.

## Control Flow

During substream initialization, `snd_pcm_timer_init()` constructs a `snd_timer_id` using card, PCM device, substream number, and stream direction, creates a timer named for playback or capture, installs the PCM timer hardware callbacks, registers it as an ALSA device, and stores it in `substream->timer`.

When hardware parameters change, `pcm_native.c` calls `snd_pcm_timer_resolution_change()` after runtime rate and period size are known. During period elapsed processing, `pcm_lib.c` calls `snd_timer_interrupt()` if `substream->timer_running` is set. During teardown, `snd_pcm_timer_done()` frees the timer device and clears the pointer.

## Dependencies

This file depends on Linux time and gcd helpers, ALSA core, PCM, and timer APIs, and `pcm_local.h` for the exported internal declarations. It assumes valid `runtime->rate` and `runtime->period_size` when recalculating resolution.

## Integration Points

- `pcm_local.h` exposes these functions only when `CONFIG_SND_PCM_TIMER` is enabled and provides no-op stubs otherwise.
- `pcm_native.c` updates timer resolution during `hw_params` and sends timer notifications for start, stop, pause, continue, suspend, and resume.
- `pcm_lib.c` emits timer interrupts from period elapsed handling.
- ALSA timer users observe PCM timing through the timers registered by this file.

## Risks

- Resolution calculation must avoid overflow in `mult * fsize`; it degrades by dividing `mult` and applying a `post` multiplier, but extreme rates or period sizes can still produce out-of-range resolution and set `-1`.
- The callbacks rely on `timer->private_data` pointing to a live substream; teardown order must prevent timer callbacks after substream destruction.
- If `runtime->rate` or `runtime->period_size` is zero, the function returns after `snd_BUG_ON()`, leaving prior resolution state unchanged.

## Test/Build Signals

Build coverage should include `CONFIG_SND_PCM_TIMER` enabled and disabled. Runtime signals include timer devices named `PCM playback ...` or `PCM capture ...`, resolution changing after `hw_params`, `timer_running` toggling on timer start/stop, timer interrupts during period elapsed callbacks, and clean timer removal during substream teardown.
