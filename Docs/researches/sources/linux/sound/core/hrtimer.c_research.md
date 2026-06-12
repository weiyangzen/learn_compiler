# Research: sources/linux/sound/core/hrtimer.c

## Purpose
This module provides an ALSA global timer backend implemented with Linux high-resolution timers. It registers the `hrtimer` global timer device and translates hrtimer callbacks into ALSA timer interrupts.

## Important APIs/Data Structures
`struct snd_hrtimer` stores the ALSA timer pointer, embedded `struct hrtimer`, and an `in_callback` guard. `hrtimer_hw` supplies ALSA timer hardware callbacks: open, close, start, and stop. `mytimer` stores the registered global timer for module exit.

## Control Flow
Module init reads `hrtimer_resolution`, creates a global timer, fills hardware properties, and registers it. Opening allocates per-instance state and initializes the hrtimer. Starting schedules the hrtimer based on `t->sticks * resolution`. The callback checks `t->running`, accounts for callback drift, calls `snd_timer_interrupt()`, and re-arms if still running. Close marks the timer stopped, cancels the hrtimer, and frees private data.

## Dependencies
It depends on ALSA timer core APIs, Linux hrtimer APIs, spinlocks on `snd_timer::lock`, and module registration infrastructure.

## Integration Points
The module is aliased as `snd-timer-<global hrtimer id>`, so ALSA timer users can select it as a global backend. It integrates entirely through `snd_timer_global_new()`, `snd_timer_global_register()`, and `snd_timer_global_free()`.

## Risks
The `in_callback` guard avoids cancel/start recursion from inside timer callbacks. Drift compensation divides by `ticks * resolution`, so timer state must keep sensible nonzero values. Close must avoid freeing `snd_hrtimer` while a callback is active.

## Test/Build Signals
Build requires hrtimer and ALSA timer support. Runtime signals include presence of the hrtimer ALSA timer, stable periodic callbacks under load, and clean module unload without hrtimer cancellation warnings.
