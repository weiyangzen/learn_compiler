# Research: sources/linux/sound/core/seq/seq_lock.c

Purpose

This file implements the sequencer use-lock synchronization helper used to wait until transient references are released before freeing shared objects.

Important APIs/Data Structures

- `snd_use_lock_sync_helper` waits for an atomic `snd_use_lock_t` count to reach zero.
- The symbol is exported for other ALSA components.
- `snd_use_lock_t` and increment/decrement macros are declared in `seq_lock.h`.

Control Flow

Free paths call `snd_use_lock_sync`, which expands to this helper with source file and line metadata. The helper loops while the atomic count is nonzero and yields/sleeps according to scheduler behavior until users drain.

Dependencies

It depends on Linux export support, ALSA core logging/debug behavior, and scheduler primitives via `seq_lock.h`.

Integration Points

Used by sequencer client, FIFO, OSS MIDI/synth, and other shared objects that use `snd_use_lock_t` to prevent freeing while in use. Exporting allows use outside this compilation unit.

Risks

If users forget to decrement the use lock, sync can wait indefinitely. If free paths omit sync, active references can become use-after-free. Busy waiting must remain scheduler-friendly.

Test/Build Signals

Build sequencer core and load/unload modules that use use locks. Stress open/close and hot-unplug paths should complete without hangs or use-after-free reports.
