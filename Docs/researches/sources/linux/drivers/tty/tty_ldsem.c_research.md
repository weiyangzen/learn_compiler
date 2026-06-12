# Research: sources/linux/drivers/tty/tty_ldsem.c

## Purpose
`tty_ldsem.c` implements the custom reader-writer semaphore used by line discipline switching. It behaves like an rwsem with timed waits and writer priority, matching TTY needs where file operations can hold read-side references while discipline changes need exclusive access.

## Important APIs/data structures
Public APIs in this file are `__init_ldsem()`, `ldsem_down_read()`, `ldsem_down_read_trylock()`, `ldsem_down_write()`, `ldsem_up_read()`, `ldsem_up_write()`, and, when lockdep debugging is enabled, `ldsem_down_read_nested()` and `ldsem_down_write_nested()`.

The core data structures are `struct ld_semaphore`, its atomic `count`, raw `wait_lock`, `read_wait` and `write_wait` lists, `wait_readers`, and local `struct ldsem_waiter` records. Count layout uses an active low field and a waiting high field through constants such as `LDSEM_ACTIVE_MASK`, `LDSEM_ACTIVE_BIAS`, `LDSEM_WAIT_BIAS`, and `LDSEM_WRITE_BIAS`.

## Control flow
Read acquisition increments the active count. If the count indicates contention or a waiting writer, `down_read_failed()` reverses the fast-path increment into a wait count, queues the task on `read_wait`, and sleeps until readers are granted or the timeout expires. Writers increment both wait and active state through `LDSEM_WRITE_BIAS`; if they do not become the sole active holder, `down_write_failed()` queues on `write_wait` and repeatedly tries `writer_trylock()`.

Unlock paths subtract the corresponding bias and call `ldsem_wake()` when active holders are gone and waiters exist. Wakeup gives priority to writers; only when no writer is queued does `__ldsem_wake_readers()` grant all queued readers at once.

## Dependencies
The implementation depends on atomic long operations, raw spinlocks, scheduler state changes, wait lists, task references, memory-ordering primitives, and lockdep hooks that model the object as an rwsem for debugging.

## Integration points
`tty_ldisc.c` uses this semaphore as `tty->ldisc_sem`. Read-side acquisitions protect active ldisc users, trylock supports IRQ-safe paths, and write-side acquisitions serialize ldisc changes, hangup teardown, and release. Nested variants are used when locking both ends of a PTY pair.

## Risks
This is low-level synchronization code, so off-by-one bias errors can deadlock or grant simultaneous readers and writers. Timeout cleanup has to handle the race where ownership is granted as the timeout expires. Reader wakeup must not split readers into stale queued and active groups after a writer times out. Because waiters are stack objects, wakeup and task-pointer clearing rely on the release/acquire protocol being correct.

## Test/build signals
Build with and without `CONFIG_DEBUG_LOCK_ALLOC`. Runtime stress should include repeated `TIOCSETD` changes while many readers and writers operate, PTY pair ldisc release, forced timeouts from `tty_ldisc_lock()`, IRQ/timer users of `ldsem_down_read_trylock()`, and lockdep checks for nested ldisc locks.
