# Research: sources/linux/sound/core/seq/seq_timer.c

## Purpose
`seq_timer.c` implements the timing engine for ALSA sequencer queues. It wraps ALSA timer instances, tracks real time and musical ticks, applies tempo/PPQ/skew, and triggers queued event dispatch on timer interrupts.

## Important APIs/Data Structures
Public APIs include `snd_seq_timer_new()`, `snd_seq_timer_delete()`, defaults/reset, open/close, start/stop/continue, tempo/PPQ/position/skew setters, and current time/tick getters. The implementation uses `struct snd_seq_timer` and `struct snd_seq_timer_tick` from `seq_timer.h`.

## Control Flow
Creation initializes defaults and zero time. Opening creates an ALSA timer instance and falls back to the global system timer if the configured timer cannot open. Starting resets position, initializes tick interval from timer resolution and preferred frequency, starts the timer, and records last update time. The interrupt callback applies skew, advances real time and tick count, records update time, then calls `snd_seq_check_queue()`.

## Dependencies
The file depends on ALSA timer core APIs, queue dispatch from `seq_queue.h`, proc/info output, and default timer module parameters declared elsewhere.

## Integration Points
Each `snd_seq_queue` owns one `snd_seq_timer`. Queue control events call timer setters/start/stop, and timer interrupts dispatch due queue events.

## Risks
PPQ changes are refused while running, but tempo and skew updates can alter scheduling immediately. Skew only accepts the fixed `SKEW_BASE`. Timer fallback can mask configuration issues. Current real time interpolation is optional and only applied by callers requesting `adjust_ktime`.

## Test/Build Signals
Signals include timer open fallback behavior, start/continue/stop return codes, tick advancement under interrupts, tempo-to-resolution changes, skew application, and `/proc` timer output when procfs support is enabled.
