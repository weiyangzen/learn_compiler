# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_range.cpp

## Purpose
This file implements intersection of two sets of address ranges. It gives sanitizer code a reusable sweep-line primitive for range algebra without embedding interval logic everywhere else.

## Important APIs/Data Structures
The exported API is `Intersect(ArrayRef<Range> a, ArrayRef<Range> b, InternalMmapVectorNoCtor<Range> &output)`. Internally it uses an `Event` struct carrying a boundary value and per-input-state deltas.

## Control Flow
The function clears the output, converts every input range into start and end events, sorts events by address, then sweeps left to right while tracking how many ranges from each input are currently active. Whenever both states are non-zero over a non-empty span, it appends or extends an output range.

## Dependencies
It depends on `sanitizer_range.h`, `ArrayRef`, `InternalMmapVector`, and the runtime `Sort` helper. Preconditions are enforced with `CHECK_LE` and debug-only state assertions.

## Integration Points
Any sanitizer component that needs range intersection can call this helper with `Range` vectors produced elsewhere. The contiguous-merge behavior means callers get normalized intersection output instead of tiny adjacent fragments.

## Risks
The algorithm assumes half-open interval semantics based on separate begin/end events; callers must be consistent about that convention. Sorting only by boundary value means identical endpoints rely on the state-update order embedded in the sweep logic rather than a custom tie-breaker.

## Test/Build Signals
This file has a small API surface, so coverage mainly comes from unit tests feeding overlapping, adjacent, nested, and empty ranges. Build-wise it just requires the common vector/sort utilities.
