# Research: sources/linux/fs/jffs2/background.c

## Purpose
This file manages the JFFS2 background garbage-collection kernel thread. It starts and stops the thread, wakes it when erase/space state requires collection, handles freezer and signal interactions, and repeatedly runs garbage-collection passes until shutdown or unrecoverable no-space conditions.

## Important APIs and Data Structures
The public functions are `jffs2_garbage_collect_trigger()`, `jffs2_start_garbage_collect_thread()`, and `jffs2_stop_garbage_collect_thread()`. The internal worker is `jffs2_garbage_collect_thread()`. The primary data structure is `struct jffs2_sb_info`, especially `gc_task`, `gc_thread_start`, `gc_thread_exit`, `erase_completion_lock`, `mtd->index`, and state inspected by `jffs2_thread_should_wake()`.

## Control Flow
Starting initializes completion objects and calls `kthread_run()` with a per-MTD name, then waits until the worker records `c->gc_task` and completes startup. Triggering requires `erase_completion_lock` and sends `SIGHUP` to the GC task when work is pending. Stopping sends `SIGKILL` under the same lock and waits for the exit completion. The worker allows `SIGKILL`, `SIGSTOP`, and `SIGHUP`, sleeps when `jffs2_thread_should_wake()` is false, throttles itself with a short interruptible timeout, handles freezer and pending signals, blocks `SIGHUP` while doing work, and runs `jffs2_garbage_collect_pass()` until it returns `-ENOSPC` or shutdown is requested.

## Dependencies
The file depends on kthreads, completions, signal handling, freezer support, scheduler helpers, MTD device metadata, JFFS2 superblock state, `jffs2_thread_should_wake()`, and `jffs2_garbage_collect_pass()` from the wider JFFS2 implementation.

## Integration Points
Mount/setup code starts the GC thread for a mounted JFFS2 instance, erase completion or space-management paths call the trigger function while holding `erase_completion_lock`, and unmount calls the stop function. The thread coordinates with erase lists and GC policy through `jffs2_sb_info` rather than owning the collection algorithm itself.

## Risks
The trigger function requires the erase completion lock; calling it without the lock violates its assertion and can race with thread exit. The worker uses signals for wake/stop semantics, so missed or mishandled signals could leave GC sleeping or stop incomplete. Returning `-ENOSPC` from a GC pass terminates the thread, which is a serious space-management failure. The deliberate throttling reduces boot-time starvation but can delay reclamation under pressure.

## Test and Build Signals
Build coverage requires JFFS2, kthread, freezer, signal, completion, and MTD support. Runtime signals include `jffs2_gcd_mtd<N>` thread creation, wakeups when dirty or erasable space crosses thresholds, clean completion on unmount, freeze/thaw behavior during suspend, and a notice followed by thread exit when garbage collection cannot make space.
