# Research: sources/linux/include/linux/swait.h

## Purpose
This header defines simple wait queues, a deterministic and stripped-down alternative to regular wait queues for realtime-sensitive code paths.

## Important APIs/Data Structures
Core structures are `struct swait_queue_head` and `struct swait_queue`. Initialization helpers include `DECLARE_SWAITQUEUE()`, `DECLARE_SWAIT_QUEUE_HEAD()`, `DECLARE_SWAIT_QUEUE_HEAD_ONSTACK()`, and `init_swait_queue_head()`. Runtime APIs include `swait_active()`, `swq_has_sleeper()`, `swake_up_one()`, `swake_up_all()`, `prepare_to_swait_exclusive()`, `prepare_to_swait_event()`, `finish_swait()`, and wait macros for uninterruptible, interruptible, timeout, and idle states.

## Control Flow
A waiter initializes an `swait_queue`, calls a prepare helper to enqueue and set task state, checks the condition, schedules if needed, and finishes by removing itself. Wakers call one of the `swake_up_*()` functions. The central `___swait_event()` macro implements the loop and handles interruptible return paths and timeout command expressions.

## Dependencies
The header depends on list handling, raw spinlocks, wait-state helpers, and `current`. It includes `linux/list.h`, `linux/stddef.h`, `linux/spinlock.h`, `linux/wait.h`, and `asm/current.h`.

## Integration Points
Simple wait queues are used where bounded IRQ and lock hold times are more important than full waitqueue flexibility, especially RT-aware code. They integrate with scheduler state constants and `schedule()`/`schedule_timeout()`.

## Risks
The header explicitly warns that `swait_active()` is lockless and requires memory-barrier pairing to avoid missed wakeups. Simple wait queues do not support mixed task states, non-exclusive waits, or custom wake callbacks. `swake_up_all()` has restrictions around IRQ-disabled use.

## Test/Build Signals
Build signals include code compiling on lockdep and non-lockdep configurations. Runtime signals include no missed wakeups under stress, correct interruptible error returns, timeout return semantics, and bounded lock hold time in RT testing.
