# Research: sources/linux/kernel/locking/rtmutex_common.h

## Purpose
Defines private RT mutex waiter structures, wake queue wrappers, proxy/futex prototypes, PI helper accessors, chain-walk mode constants, initialization helpers, and debug hooks shared by RT mutex implementation files.

## Important APIs/Data Structures
- `struct rt_waiter_node` stores rb-tree node, priority, and deadline sort keys.
- `struct rt_mutex_waiter` represents a task blocked on an RT mutex and contains both lock-waiter and owner-PI tree nodes.
- `struct rt_wake_q_head` wraps a normal `wake_q_head` plus a special RT-lock task pointer.
- `DEFINE_RT_WAKE_Q()` initializes RT wake queues.
- Helper functions expose top waiter, task PI waiter state, base initialization, waiter initialization, and owner extraction.
- `enum rtmutex_chainwalk` selects minimum or full PI chain walking.

## Control Flow
- RT mutex code initializes waiters on the stack before enqueueing and poisons them under debug configs.
- Top-waiter helpers read cached rb-tree leftmost entries while `wait_lock` or `pi_lock` is held.
- `__rt_mutex_base_init()` initializes `wait_lock`, empty waiters tree, and NULL owner.
- Proxy/futex function prototypes connect futex PI operations to the core implementation.

## Dependencies
- Depends on debug locks, public rtmutex definitions, task structures, rb-trees through included public headers, and wake queues.
- Some definitions are guarded by `CONFIG_RT_MUTEXES` because RCU code includes this header unconditionally.

## Integration Points
- Included by `rtmutex.c` and `rtmutex_api.c`.
- Futex PI code relies on declared proxy and futex-specific functions.
- Scheduler PI state accesses use `task_has_pi_waiters()` and `task_top_pi_waiter()`.
- PREEMPT_RT spin/rwlock substitution uses `TASK_RTLOCK_WAIT` waiter initialization.

## Risks
- Waiter nodes are sorted under different locks; copying priority/deadline fields must remain consistent with locking rules in `rtmutex.c`.
- Top-waiter helpers assume non-empty trees where appropriate; misuse can dereference invalid rb-tree entries.
- Header is shared with code that may build without RT mutexes, so guards must prevent invalid references.

## Test/Build Signals
- Build with and without `CONFIG_RT_MUTEXES`, `CONFIG_DEBUG_RT_MUTEXES`, and `CONFIG_PREEMPT_RT`.
- Lockdep assertions in top-waiter helpers and debug waiter poisoning catch misuse during rtmutex and futex PI tests.
