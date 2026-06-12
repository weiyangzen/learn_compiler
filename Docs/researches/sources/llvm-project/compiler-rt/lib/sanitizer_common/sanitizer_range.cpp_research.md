# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_range.cpp

## Purpose
Implements intersection of two sorted range arrays into an output vector.

## Important APIs/Data Structures
- Local `Event` records a range boundary position and whether it is an end.
- `Intersect(ArrayRef<Range> a, ArrayRef<Range> b, InternalMmapVector<Range> *out)` is the exported algorithm.

## Control Flow
The function converts each range endpoint into events for both inputs, sorts all events by position with start-before-end ordering, and scans them while maintaining an active coverage count. When coverage rises to two, it starts an output interval; when it falls below two, it closes the interval.

## Dependencies
Depends on `sanitizer_range.h`, `InternalMmapVector`, `ArrayRef`, and sanitizer `Sort` helper.

## Integration Points
Any sanitizer code that needs overlap of address intervals can use this small utility; it complements module maps, shadow ranges, or memory profile processing.

## Risks
The algorithm assumes meaningful half-open ranges and does not validate sorted/non-overlapping input beyond event sorting. Empty ranges can create zero-length output if callers supply degenerate intervals.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Unit tests should include adjacent ranges, nested ranges, empty inputs, duplicate boundaries, and non-overlapping arrays.
