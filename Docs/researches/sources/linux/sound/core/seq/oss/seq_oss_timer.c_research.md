# Research: sources/linux/sound/core/seq/oss/seq_oss_timer.c

Purpose

This file implements the OSS sequencer timer abstraction on top of ALSA sequencer queue tempo and queue-control events. It translates OSS tempo/timebase and start/stop/continue commands into ALSA queue operations.

Important APIs/Data Structures

- Public APIs include `snd_seq_oss_timer_new`, delete, start, stop, continue, tempo, ioctl, and current tick access through the header.
- Constants define OSS tempo and timebase bounds.
- `calc_alsa_tempo` converts OSS tempo/timebase into ALSA tempo fields.
- `send_timer_event` sends queue-control events through the OSS sequencer client.

Control Flow

Session open allocates a timer with defaults. Timer ioctls and timer event records call start/stop/continue/tempo/timebase handlers. Tempo changes compute ALSA queue tempo and issue control ioctls or events for the session queue. Current tick is read from the timer state and used by event scheduling.

Dependencies

It depends on shared OSS timer/device state, OSS event constants, ALSA sequencer queue-control APIs through `snd_seq_oss_control` and dispatch helpers, and Linux allocation.

Integration Points

`seq_oss_init.c` allocates/deletes/stops timers. `seq_oss_ioctl.c` delegates timer ioctls. `seq_oss_event.c` and `seq_oss_rw.c` consume timer events and current ticks for scheduling. `seq_oss_writeq.c` uses timer wakeups for sync behavior.

Risks

Tempo/timebase clamping affects timing compatibility with OSS applications. Realtime versus tick scheduling changes whether events are dispatched immediately or enqueued. Queue-control failures can leave timer state inconsistent with ALSA queue state.

Test/Build Signals

Runtime tests should issue OSS timer ioctls for start, stop, continue, tempo, timebase, and gettime, then verify event scheduling and sync behavior. Boundary tests should use minimum and maximum tempo/timebase values.
