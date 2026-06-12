# Research: sources/gcc/libgomp/config/accel/ptrlock.h

## Purpose
This header defines a small accelerator-side pointer lock that combines one-time publication and lock acquisition in a single pointer-sized word.

## Important APIs/Data Structures
`gomp_ptrlock_t` is a `void *`, and the inline API is `gomp_ptrlock_init`, `gomp_ptrlock_get`, `gomp_ptrlock_set`, and `gomp_ptrlock_destroy`. The comment documents four states: `NULL`, owned-by-me, waiter-present, and published-pointer.

## Control Flow
`gomp_ptrlock_get` first loads the word; if it already holds a published pointer (`> 2`) it returns it. Otherwise it tries to change `0` to `1` to claim initialization rights, or spins until another thread publishes a non-transient value.

## Dependencies
It depends on atomic load/store/compare-exchange builtins and the libgomp memory-model macros.

## Integration Points
This primitive is useful where generic code needs to lazily construct and then publish a pointer without allocating a heavier mutex object on the accelerator.

## Risks
The encoding relies on invalid low integer values in a pointer word, so it assumes real published pointers are never `0`, `1`, or `2`. Busy waiting also makes stalled publishers visible as hangs.

## Test/Build Signals
Signals include correct one-writer publication, stable pointer reads by racing consumers, and successful compilation on pointer-sized atomic targets.
