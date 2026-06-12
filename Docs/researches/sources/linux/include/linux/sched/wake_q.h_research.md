# Research: sources/linux/include/linux/sched/wake_q.h

## Purpose
Defines wake queues: temporary lists of tasks whose wakeups are deferred until after a lock or critical section is released.

## Important APIs/Data Structures
Defines `struct wake_q_head`, `WAKE_Q_TAIL`, `WAKE_Q_HEAD_INITIALIZER`, `DEFINE_WAKE_Q()`, `wake_q_init()`, `wake_q_empty()`, `wake_q_add()`, `wake_q_add_safe()`, `wake_up_q()`, and raw spin unlock helpers `raw_spin_unlock_wake()`, `raw_spin_unlock_irq_wake()`, and `raw_spin_unlock_irqrestore_wake()`.

## Control Flow
A wake queue starts with a tail sentinel. Callers add tasks that have already been internally marked for wakeup and hold task references until `wake_up_q()` performs wakeups. The unlock helpers disable preemption, unlock a raw spinlock, wake the queue, and reinitialize it.

## Dependencies
Includes `linux/sched.h`; relies on `struct wake_q_node` embedded in `task_struct`, raw spinlocks, preemption guards, and task wakeup internals.

## Integration Points
Used by futexes, mutexes, and scheduler-adjacent locking paths that need to batch wakeups outside lock hold time.

## Risks
A task must not be abandoned in a wake queue; every add requires a later `wake_up_q()`. A task cannot be in two wake queues simultaneously. Wakeups can be spurious, so sleepers must loop on their condition.

## Test/Build Signals
Build with locking users. Runtime signals include futex/mutex wake batching tests, lockdep/preemption checks, and wake queue reuse after unlock helper calls.
