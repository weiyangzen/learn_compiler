# Research: sources/linux/include/linux/hrtimer_types.h

## Purpose
This header contains the basic public hrtimer type definitions and callback return enum.

## Important APIs/Data Structures
`enum hrtimer_restart` defines `HRTIMER_NORESTART` and `HRTIMER_RESTART`. `struct hrtimer` stores the timerqueue node, base pointer, queued/relative/soft/hard/lazy flags, soft expiry, and callback function pointer.

## Control Flow
Hrtimer core queues the timer node by expiry, invokes the callback when due, and uses the callback return value to decide whether the timer is restarted. Flags record mode choices made when the timer was started.

## Dependencies
It includes `linux/types.h` and `linux/timerqueue_types.h`, and forward-declares `struct hrtimer_clock_base`.

## Integration Points
`hrtimer.h` and many kernel users include this type definition indirectly for embedded `struct hrtimer` fields in subsystem objects.

## Risks
The structure is initialized only through hrtimer setup helpers. Direct field manipulation outside documented helpers can corrupt queue state, callback context selection, or restart behavior.

## Test/Build Signals
Compilation catches type visibility. Runtime hrtimer tests should verify callback restart/no-restart behavior, queued state tracking, and mode flag propagation from setup/start calls.
