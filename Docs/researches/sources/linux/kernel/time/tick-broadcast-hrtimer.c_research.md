# Research: sources/linux/kernel/time/tick-broadcast-hrtimer.c

## Purpose
This file provides an hrtimer-backed pseudo clock-event device that can serve as the tick broadcast source. It lets generic broadcast code emulate local clock events for CPUs whose local event device stops in deep idle, even when no separate hardware broadcast device is available.

## Important APIs/data structures
The global `bctimer` is the backing hrtimer. `ce_broadcast_hrtimer` is the registered `clock_event_device` with oneshot and hrtimer features. Important callbacks are `bc_shutdown()`, `bc_set_next()`, `bc_handler()`, and the exported setup entry `tick_setup_hrtimer_broadcast()`.

## Control flow
`tick_setup_hrtimer_broadcast()` initializes `bctimer` with `bc_handler()` on `CLOCK_MONOTONIC` and registers the pseudo clock-event device. The broadcast core calls `bc_set_next()` under `tick_broadcast_lock` to start the hrtimer at an absolute expiry and then records the CPU currently owning the hrtimer base in `bc->bound_on`. When the hrtimer fires, `bc_handler()` invokes the broadcast device event handler, usually the oneshot broadcast handler in `tick-broadcast.c`. Shutdown attempts a non-blocking cancel to avoid lock inversions with an in-flight broadcast callback.

## Dependencies
The file depends on hrtimers, clockevents, CPU masks, SMP state, and the internal tick broadcast contract from `tick-internal.h`. It assumes the broadcast core serializes set-next operations with `tick_broadcast_lock`.

## Integration points
`tick-broadcast.c` treats this pseudo device like any other broadcast `clock_event_device`, but has special checks for `CLOCK_EVT_FEAT_HRTIMER` to avoid local recursion and prevent the CPU owning the hrtimer broadcast from entering deep idle. `tick_broadcast_setup_oneshot()` and `___tick_broadcast_oneshot_control()` program and reason about this device through the generic clockevents interface.

## Risks
The main risk is livelock or deadlock around hrtimer cancellation while the broadcast handler holds or waits for broadcast locks; the file intentionally avoids blocking cancellation. Another risk is incorrect `bound_on` tracking, which could let the CPU running the broadcast hrtimer enter a state where it cannot fire the wakeup. Hrtimer-based broadcast can recurse into hrtimer expiry if local delivery is not suppressed.

## Test/build signals
Build coverage requires generic clockevents broadcast with hrtimer broadcast support. Runtime signals include successful registration of `bc_hrtimer`, correct wakeups from deep idle on systems lacking a hardware broadcast source, and no broadcast recursion or CPU idle hangs under NO_HZ oneshot operation.
