# Research: sources/gcc/libgomp/loop_ull.c

## Purpose
Provides the unsigned-`long long` variant of libgomp loop scheduling. It mirrors `loop.c` for loops whose canonical form is represented with 64-bit unsigned bounds, including descending iteration support, ordered/doacross handling, and runtime schedule dispatch.

## Important APIs/Data Structures
- `typedef unsigned long long gomp_ull`: file-local iteration type used by all exported ABI functions.
- `gomp_loop_ull_init`: initializes `struct gomp_work_share` fields `chunk_size_ull`, `end_ull`, `incr_ull`, `next_ull`, and direction bits in `mode`.
- `GOMP_loop_ull_*_start` / `GOMP_loop_ull_*_next`: exported entry points for static, dynamic, guided, runtime, ordered, doacross, and nonmonotonic aliases.
- `gomp_adjust_sched`: shared runtime/clause schedule normalization for unsigned loops.
- `struct gomp_work_share`: reused from core libgomp, but this file fills its `_ull` members and uses `mode|=2` to mark descending iteration.

## Control Flow
- Each `_start` routine uses `gomp_work_share_start` so only the first thread initializes the shared descriptor.
- `gomp_loop_ull_init` canonicalizes empty loops, scales dynamic chunk sizes by increment, and records direction via the `up` flag.
- `GOMP_loop_ull_runtime_start` and `GOMP_loop_ull_start` resolve schedule kind, then route to static/dynamic/guided setup or the iterator dispatch alias.
- Ordered variants replicate the signed-loop protocol: initialize ordered state for static schedules, or lock around the first dynamic/guided allocation and call `gomp_ordered_first`.
- Doacross variants force the primary iteration space to `0 .. counts[0]-1` and use `gomp_doacross_ull_init` for multi-dimensional dependence metadata.
- `GOMP_loop_ull_runtime_next` and `GOMP_loop_ull_ordered_runtime_next` branch on `work_share->sched` to replenish chunks until exhaustion.

## Dependencies
- `libgomp.h` for runtime types and helper declarations.
- Unsigned iterator helpers: `gomp_iter_ull_static_next`, `gomp_iter_ull_dynamic_next[_locked]`, `gomp_iter_ull_guided_next[_locked]`.
- Work-share, ordered, doacross, and reduction helpers shared with the signed loop implementation.
- `gomp_icv` for runtime schedule lookup.

## Integration Points
- Used by compiler-generated `GOMP_loop_ull_*` calls when loop induction variables are lowered to unsigned 64-bit form.
- Shares the same taskgroup reduction and ordered/doacross infrastructure as `loop.c`, so changes here must stay behaviorally aligned with the signed implementation.
- `mode` bit conventions are consumed by iterator helpers outside this file.

## Risks
- This file intentionally duplicates `loop.c` structure; divergence between the two can create type-specific bugs that are hard to notice.
- Direction handling is encoded indirectly via `up` and `mode|=2`; iterator helpers must interpret that bit consistently.
- Fast atomic paths are only enabled on `HAVE_SYNC_BUILTINS && __LP64__`; 32-bit or no-atomic builds use different locking behavior.
- Unsigned overflow reasoning in dynamic scheduling is subtle, especially for descending loops with negated chunk sizes.

## Test/Build Signals
- Uses the same alias/wrapper export scheme as `loop.c`, so symbol coverage depends on `HAVE_ATTRIBUTE_ALIAS`.
- Compile-time path selection depends on both atomics and LP64; platform matrix testing matters.
- No standalone assertions beyond runtime `abort()` on invalid schedules; confidence comes from OpenMP loop regression tests that exercise 64-bit induction variables.
