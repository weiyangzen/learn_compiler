# Research: sources/linux/sound/core/seq/oss/seq_oss_timer.h

Purpose

This header defines the per-session OSS sequencer timer state and declares timer operations used by ioctl, event conversion, write scheduling, and queue synchronization.

Important APIs/Data Structures

- `struct seq_oss_timer` stores the owning `seq_oss_devinfo`, current tempo/timebase, realtime flag, running state, and current tick.
- Declared APIs allocate/delete timers, start/stop/continue, set tempo, handle ioctls, and report current tick.
- `snd_seq_oss_timer_reset` aliases start behavior.

Control Flow

Open allocates the timer, timer ioctls and OSS timer events mutate it, writes read `cur_tick` for event timestamps, and reset/release stops and deletes it.

Dependencies

It includes `seq_oss_device.h` and therefore ALSA sequencer types and shared session state.

Integration Points

Used by `seq_oss_init.c`, `seq_oss_ioctl.c`, `seq_oss_event.c`, `seq_oss_rw.c`, and `seq_oss_writeq.c`. It is the local timing contract for OSS event scheduling.

Risks

The timer object is referenced by multiple per-session paths; callers must not use it after release. Current tick and running/realtime flags must stay coherent with ALSA queue operations.

Test/Build Signals

Build OSS sequencer and exercise timer ioctls plus event scheduling. Reset and close should stop/delete timers without use-after-free warnings.
