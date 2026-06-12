# Research: sources/linux/lib/test_lockup.c

## Purpose
- A configurable module for deliberately generating lockups, stalls, long waits, lock contention, allocation pressure, and blocked filesystem locks to exercise watchdogs and debugging paths.

## Important APIs/Data Structures
- Module parameters configure timing, cooldown, iterations, all-CPU execution, task wait state, hrtimer use, iowait accounting, lock mode, reacquire behavior, watchdog touching, `cond_resched()`, lock-wait measurement, IRQ/BH/preempt/RCU disabling, target lock pointers, page allocation, and file-based locks.
- `test_lock()` acquires selected locks and disables contexts in a fixed order while optionally measuring wait time.
- `test_unlock()` releases them in reverse order.
- `test_lockup()` runs the timed loop, optional allocations, watchdog touches, rescheduling, and lock reacquisition.
- `test_work_fn()` runs per-CPU work when `all_cpus` is enabled.

## Control Flow
- Module init parses the requested wait state, adjusts GFP flags, validates unsafe kernel pointers and optional spinlock magic, and rejects sleeping while atomic contexts are held.
- Optional file parameters map inode, mapping, or superblock semaphores into the generic rwsem lock pointer.
- The test either runs on the loading CPU or queues high-priority work on every online CPU and waits for completion.
- After the loop, it logs maximum lock wait, allocation failures, total duration, closes any file, and returns `-EAGAIN` unless interrupted.

## Dependencies
- Depends on scheduler, delay, CPU hotplug, workqueue, watchdog, MM, user access safety, file, lock, and module parameter APIs.
- Debug spinlock validation depends on `CONFIG_DEBUG_SPINLOCK` and has separate PREEMPT_RT layouts.

## Integration Points
- Integrates with the module loader as an intentionally failing/one-shot diagnostic module whose load performs the test.
- Exercises kernel watchdogs, lock validators, scheduler states, filesystem semaphores, and page allocator behavior.

## Risks
- This module intentionally can hang CPUs or block critical locks; it should only be used in controlled test systems.
- Unsafe lock pointer parameters are powerful and can crash the kernel if the address is wrong despite nofault validation.
- Combining sleep states with IRQ/preempt/RCU/spinlock contexts is rejected, but other parameter combinations can still be disruptive.
- The normal return is `-EAGAIN`, so a failed module load can still mean the requested lockup test ran.

## Test/Build Signals
- Build signal is successful module compilation.
- Runtime signals are kernel logs starting with `START`, per-CPU `Start` and `Finish`, optional wait/allocation summaries, and final duration.
- Error signals include `-EINVAL` for invalid state or unsafe sleep-in-atomic combinations and `-EINTR` if the loading task receives a signal.
