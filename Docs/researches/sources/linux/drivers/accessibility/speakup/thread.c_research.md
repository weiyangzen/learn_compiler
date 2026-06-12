# Research: sources/linux/drivers/accessibility/speakup/thread.c

## Purpose
This file implements the Speakup worker thread and its wait queue. It is the asynchronous execution loop that turns buffered speech work and queued beeps into device activity.

## Important APIs/Data Structures
`DECLARE_WAIT_QUEUE_HEAD(speakup_event)` is exported for the rest of Speakup. The main entry point is `speakup_thread(void *data)`. It snapshots `spk_unprocessed_sound` into a local `struct bleep`, consults global `synth`, `speakup_info.flushing`, and synth-buffer emptiness, then performs side effects.

## Control Flow
The thread holds `spk_mutex` around its high-level loop. Inside, it repeatedly prepares an interruptible wait on `speakup_event`, checks three wake conditions under `speakup_info.spinlock` (`kthread_should_stop()`, pending sound, or pending synth catch-up/flush work), and sleeps if nothing is ready. When awakened, it emits any queued beep with `kd_mksound()`, invokes `synth->catch_up(synth)` when the active synth is alive, and finally calls `speakup_start_ttys()` to resume deferred tty work.

## Dependencies
It depends on `spk_types.h`, `speakup.h`, and `spk_priv.h` for global state, the active synth pointer, the synth buffer predicates, the global mutex, and tty restart helpers. It also depends on kthread and waitqueue infrastructure.

## Integration Points
`synth.c` wakes this thread via the timer callback, `wake_up_interruptible_all(&speakup_event)`, and `wake_up_process(speakup_task)`. Any other Speakup path that queues sound or buffered speech can use the exported wait queue to trigger progress.

## Risks
The thread intentionally releases `spk_mutex` before sleeping and reacquires it after wake-up, so callers must not assume uninterrupted ownership across wait cycles. `synth->catch_up()` is documented as lock-owning and may sleep; buggy backends can stall overall Speakup progression. Because the thread snapshots `spk_unprocessed_sound` and then clears it, lost-update bugs are possible if upstream code violates the spinlock protocol.

## Test/Build Signals
Build signals are the exported `speakup_event` symbol and the dependency on a valid `speakup_task`/`synth` setup from the rest of Speakup. Runtime checks should confirm that queued speech wakes the thread, beeps are emitted, tty restart happens after catch-up, and thread stop requests break the loop cleanly.
