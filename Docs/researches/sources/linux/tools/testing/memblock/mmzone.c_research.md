# Research: sources/linux/tools/testing/memblock/mmzone.c

## Purpose
Implements the minimal mmzone symbols declared by the simulator's `linux/mmzone.h`.

## Important APIs/data structures
Defines `first_online_pgdat()`, `next_online_pgdat()`, and `atomic_long_set()`. The pgdat functions return `NULL`; `atomic_long_set()` is a no-op.

## Control flow
There is no meaningful runtime flow. Iteration over online pgdats terminates immediately because the first function returns `NULL`.

## Dependencies
Includes `<linux/mmzone.h>` for types and declarations.

## Integration points
Links with the memblock simulator to satisfy kernel mmzone references without modeling actual node/zone state.

## Risks
Any simulator test expecting real online pgdat traversal or managed page accounting will not be represented. The no-op `atomic_long_set()` can hide accounting side effects.

## Test/build signals
Build/link success and absence of tests requiring online pgdats indicate the stub remains sufficient.
