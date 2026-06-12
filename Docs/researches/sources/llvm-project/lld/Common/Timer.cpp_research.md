# Research: sources/llvm-project/lld/Common/Timer.cpp

## Purpose
This file implements simple hierarchical timers used by lld to report elapsed time for major phases. It provides RAII timing through `ScopedTimer` and formatted percentage output through `Timer`.

## Important APIs/Data Structures
`ScopedTimer` records a high-resolution start time and adds elapsed nanoseconds to a `Timer` on `stop` or destruction. `Timer` stores a name, accumulated total duration, and child timer pointers. `Timer::print` prints children first, a separator, then the total. `millis` converts accumulated nanoseconds to milliseconds. The private recursive `print` formats indentation, milliseconds, and percentage of a supplied total.

## Control Flow
Code creates a `ScopedTimer` around a phase. When the scope exits or `stop` is called, time is accumulated once and the scoped timer is nulled. At reporting time, root timers print nonzero children recursively and then their own total through the common `message` function.

## Dependencies
The file depends on common timer declarations, common message output, LLVM small strings and formatting, chrono, and ratio.

## Integration Points
COFF writer and symbol table LTO paths instantiate scoped timers for code layout, LTO, output commit, and other phases. Output goes through `ErrorHandler.cpp`, so it obeys disabled-output/test modes.

## Risks
Timers are not synchronized; concurrent updates to the same timer would race. Percentages divide by the supplied total duration, so zero-duration totals would be problematic, though printing generally requires elapsed work. Child pointers are raw and assume timer objects outlive their parent report.

## Test/Build Signals
Tests usually validate presence or shape of timing output only in controlled modes. Build signals include chrono type compatibility and formatting API stability.
