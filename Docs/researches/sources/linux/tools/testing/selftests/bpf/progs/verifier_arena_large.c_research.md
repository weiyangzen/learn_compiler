# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_arena_large.c

## Purpose
This verifier test stresses large BPF arena allocations, reservations, partial reservations, freeing, and broad page access patterns.

## Important APIs and Data Structures
The central data structure is the `arena` map. Programs include `big_alloc1`, `access_reserved`, `request_partially_reserved`, `free_reserved`, `alloc_pages`, `big_alloc2`, and `big_alloc3`. Helpers/kfuncs include `bpf_arena_alloc_pages`, `bpf_arena_reserve_pages`, `bpf_arena_free_pages`, and `bpf_for`.

## Control Flow
Syscall programs request large arena regions, touch reserved memory, test overlapping reservation behavior, and free pages. The socket variants broaden verifier coverage for large address calculations.

## Dependencies
The source depends on experimental arena APIs, common arena macros, and loop support through `bpf_for`.

## Integration Points
The selftest runner loads and executes syscall sections to ensure large arena operations succeed with annotated return values.

## Risks
Large allocation tests can be sensitive to configured arena size, page size, and kernel memory availability. Verifier range reasoning must keep large offsets bounded.

## Test/Build Signals
Expected signals are successful load and annotated zero returns for valid large arena operations.
