# Research: sources/gcc/libgomp/iter_ull.c

## Purpose
`iter_ull.c` is the unsigned-long-long counterpart to `iter.c`. It implements static, dynamic, and guided work-sharing for loop bounds represented as `unsigned long long`.

## Important APIs/Data Structures
- Type alias: `typedef unsigned long long gomp_ull`.
- Scheduling helpers: `gomp_iter_ull_static_next`, `gomp_iter_ull_dynamic_next_locked`, `gomp_iter_ull_guided_next_locked`.
- Lock-free variants on 64-bit targets with sync builtins: `gomp_iter_ull_dynamic_next`, `gomp_iter_ull_guided_next`.
- Uses `struct gomp_work_share` fields `next_ull`, `end_ull`, `incr_ull`, `chunk_size_ull`, plus `mode` bits for direction/fast-path control.

## Control Flow
- `gomp_iter_ull_static_next` mirrors the signed static scheduler, but uses `mode` to distinguish increasing vs decreasing iteration spaces.
- Dynamic helpers reserve chunks from `ws->next_ull`; the locked version updates under an external lock, while the atomic version uses fetch-add or CAS on `next_ull`.
- Guided helpers compute a shrinking chunk size from remaining work and thread count, again respecting increasing vs decreasing iteration mode.
- The atomic variants are compiled only when both sync builtins exist and the platform is `__LP64__`, reflecting the need for reliable 64-bit atomic operations.

## Dependencies
- Depends on `libgomp.h` and `stdlib.h`.
- Shares the same work-share and team/thread contracts as `iter.c`.
- Build behavior depends on `HAVE_SYNC_BUILTINS` and `__LP64__`.

## Integration Points
- Used by the `GOMP_loop_ull_*` entry points declared in `libgomp_g.h`.
- Higher-level loop code selects this path for loops lowered to unsigned 64-bit bounds rather than signed `long`.

## Risks
- Unsigned wraparound makes bugs harder to detect than in the signed scheduler.
- The meaning of `mode` bits is implicit; any producer/consumer mismatch between setup code and iterator code will allocate incorrect ranges.
- 64-bit lock-free behavior exists only on a subset of targets, so locked and atomic implementations both need coverage.

## Test/Build Signals
- Clear compile-time split between portable locked behavior and LP64 atomic fast paths.
- Important runtime tests include large iteration counts, decreasing loops, and chunk boundaries near `end_ull`.
- Like `iter.c`, correctness failures show up as dropped or duplicated iterations rather than clean crashes.
