# Research: sources/linux/include/linux/rwlock_rt.h

## Purpose
This header provides the PREEMPT_RT rwlock API mapping, where reader/writer locks are implemented with RT-aware blocking primitives rather than raw spinning.

## Important APIs/Data Structures
It declares `__rt_rwlock_init()`, `rt_read_lock()`, `rt_read_trylock()`, `rt_read_unlock()`, `rt_write_lock()`, `rt_write_lock_nested()`, `rt_write_trylock()`, and `rt_write_unlock()`. Public wrappers define `read_lock*()`, `write_lock*()`, trylock, unlock, irqsave, and bh variants over these RT helpers.

## Control Flow
Initialization prepares the embedded `rwbase_rt` and optional lockdep metadata. Read/write lock wrappers call RT implementations directly. Bottom-half variants explicitly disable/enable BH around the RT lock, while IRQ variants do not disable interrupts and irqsave variants set saved flags to zero.

## Dependencies
The file must be included via `spinlock_rt.h`. It depends on `rwlock_t` from RT `rwlock_types.h`, `rwbase_rt`, lockdep class keys, local BH helpers, and PREEMPT_RT implementation functions.

## Integration Points
PREEMPT_RT builds use this header to preserve the rwlock API while changing semantics to sleeping/PI-aware behavior where appropriate. It integrates with lockdep and the shared RT rwbase state.

## Risks
IRQ save/restore wrappers intentionally do not save real IRQ state in this RT mapping; code assuming hard IRQ disabling from rwlock APIs can be wrong on RT. `rwlock_is_contended()` is stubbed to zero, so it is not a diagnostic source under RT.

## Test/Build Signals
Build PREEMPT_RT with and without debug lock allocation. Runtime checks should cover lock acquisition in contexts permitted by RT semantics, bh variants, nested write lockdep behavior, and irqsave callers expecting flags restoration.
