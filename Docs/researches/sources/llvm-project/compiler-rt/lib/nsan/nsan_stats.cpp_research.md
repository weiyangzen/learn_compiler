# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_stats.cpp

## Purpose
This file implements NSan statistics aggregation and printing.

## Important APIs/Data Structures
It implements `Stats`, helper `Key(CheckTypeT, StackId)`, generic `UpdateEntry`, `CheckTypeDisplay`, `Stats::Print`, global `nsan_stats`, and `InitializeStats`. Storage is allocated in an aligned static placeholder through placement new.

## Control Flow
`Stats` initializes mmap-backed vectors. Each `Add*` method unwinds a stack, interns it in the stack depot, maps `(check type, stack id)` to a vector entry, locks the associated mutex, creates or updates the entry, and increments counters or max relative error. `Print` locks each vector and emits per-stack aggregate summaries, including total invalid/unknown load-tracking counts.

## Dependencies
The file depends on sanitizer common printing, placement new, stack depot, stacktrace, symbolizer support, and C assert/stdio.

## Integration Points
`nsan.cpp` calls `InitializeStats` during runtime startup, records check/warning events based on flags, and exposes `__nsan_print_accumulated_stats`. Exit printing is registered when `print_stats_on_exit` is true.

## Risks
Stats paths perform unwinding and locking, so they should remain gated by flags. The destructor only prints a deletion message and is not normally part of teardown. Printing from sanitizer runtime contexts can interact with symbolization and output formatting constraints.

## Test/Build Signals
Runtime validation requires enabling stats flags and checking that repeated checks/warnings aggregate by stack, max relative error is retained, and load-tracking totals are printed.
