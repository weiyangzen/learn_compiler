# Research: sources/linux/include/trace/events/lock.h

## Purpose
`lock.h` defines lockdep/locking tracepoints for acquisition, release, contention, acquired, and contention timing boundaries.

## Important APIs/data structures
- `TRACE_SYSTEM` is `lock`.
- Trace events: `lock_acquire`, `contention_begin`, `contention_end`, `lock_release`, `lock_contended`, `lock_acquired`
- Event classes/templates: `lock`
- Events record lock names, lockdep addresses, lock addresses, acquisition flags, trylock/read/check parameters, nest lock, and return/status.

## Control flow
Locking instrumentation emits acquire before lock attempts, contention begin/end when waiting, acquired when successful, and release when unlocking.

## Dependencies
- Direct includes: `linux/sched.h`, `linux/tracepoint.h`, `linux/lockdep.h`, `trace/define_trace.h`
- Includes `linux/sched.h`, `linux/tracepoint.h`, and `linux/lockdep.h`; depends on lockdep maps when enabled.

## Integration points
Used by lock analysis and latency tooling to correlate blocking, ownership, and lock class behavior.

## Risks
Tracepoint availability and fields depend on lockdep/locking config; high-frequency locks can produce huge traces and perturb contention.

## Test/build signals
Build signal is lockdep tracepoint compatibility; runtime signal is `events/lock/*` with lock tracing enabled.
