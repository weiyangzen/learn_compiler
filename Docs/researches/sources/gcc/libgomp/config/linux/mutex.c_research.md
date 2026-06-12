# Research: sources/gcc/libgomp/config/linux/mutex.c

## Purpose
Implements the Linux futex-backed slow paths for libgomp's private mutex type. The fast path lives inline in `mutex.h`; this file handles contention and wakeups.

## Important APIs/Data Structures
- `gomp_mutex_lock_slow(gomp_mutex_t *mutex, int oldval)` transitions a contended integer mutex from spinning to futex wait.
- `gomp_mutex_unlock_slow(gomp_mutex_t *mutex)` wakes one waiter with `futex_wake`.
- Global integers `gomp_futex_wake` and `gomp_futex_wait` cache futex opcode values, initially with `FUTEX_PRIVATE_FLAG`.

## Control Flow
- `gomp_mutex_lock_slow` first spins while `oldval == 1`; on timeout it atomically stores `-1` as a waiting marker and sleeps.
- If spinning observes an unlock, it retries CAS from `0` to `1` and returns on success.
- The second loop repeatedly exchanges `-1` into the mutex until it sees `0`, using `do_wait` between attempts.
- `gomp_mutex_unlock_slow` does not clear the lock itself; it assumes the caller already exchanged `0` and only performs the futex wake.

## Dependencies
- Includes `wait.h` for `do_spin`, `do_wait`, `futex_wait`, `futex_wake`, and memory-model macros.
- Depends on architecture-specific futex helpers pulled indirectly by `wait.h`.

## Integration Points
- Called only from inline wrappers in `sources/gcc/libgomp/config/linux/mutex.h`.
- Participates in libgomp team/task synchronization wherever `gomp_mutex_t` protects internal state.

## Risks
- Correctness depends on the integer state convention: `0` unlocked, `1` locked/no waiters, `-1` waiters present.
- Mis-specified memory ordering would break lock handoff under contention.
- The private-futex optimization is mutable global state; fallback behavior must stay race-tolerant when `ENOSYS` clears the private flag.

## Test/Build Signals
- Requires Linux futex support and a matching `<futex.h>` implementation selected by the target configuration.
- Build health is implied when mutex users link and contested synchronization tests stop hanging or spinning indefinitely.
