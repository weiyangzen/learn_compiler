# Research: sources/linux/sound/core/seq/seq_timer.h

## Purpose
`seq_timer.h` defines ALSA sequencer timer state, inline time helpers, comparison routines, and the timer API used by sequencer queues.

## Important APIs/Data Structures
`struct snd_seq_timer_tick` stores current tick, nanoseconds per tick, and accumulated fraction. `struct snd_seq_timer` stores running/initialized flags, tempo, PPQ, real time, tick state, ALSA timer id/instance, ticks per period, preferred resolution, skew, tempo base, last update timestamp, and lock.

## Control Flow
Inline helpers update ticks from elapsed nanoseconds, compare tick or real timestamps, normalize nanoseconds, and add real-time durations. External functions manage timer lifecycle and queue-visible time control.

## Dependencies
The header depends on ALSA timer and sequencer kernel definitions. It forward-declares `struct snd_seq_queue` to avoid a direct queue header cycle.

## Integration Points
`seq_prioq.c` uses timestamp comparisons, `seq_queue.c` uses timer lifecycle and current-time getters, and `seq_timer.c` implements the declared API. Default timer configuration symbols are shared with module parameter code elsewhere.

## Risks
The comparison helpers return boolean-like values rather than three-way ordering, while `seq_prioq.c` implements its own relative comparison where needed. Nanosecond normalization handles overflow by repeated subtraction, so very large increments rely on bounded timer-period inputs.

## Test/Build Signals
Compile signals include timer and sequencer integration. Runtime checks should confirm tick update arithmetic, real-time normalization, timestamp comparisons, and timer state transitions visible through queue behavior.
