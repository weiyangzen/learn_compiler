# Research: sources/llvm-project/bolt/test/X86/Inputs/inlinee.cpp

## Purpose
This C++ fixture supplies the external callee used by `inlined.cpp`, giving tests a tiny function that returns a constant string.

## Important APIs/Data Structures
The file defines `const char* question()`. The only data structure is the string literal `"What do you get if you multiply six by nine?"`.

## Control Flow
`question()` returns the address of the string literal and has no branches or side effects.

## Dependencies
The source has no library dependencies. It depends only on C++ compilation and linkage with callers that declare `question()`.

## Integration Points
When linked with `inlined.cpp`, this function forms a cross-translation-unit call that BOLT can inspect, inline, or use for debug attribution tests. The string literal also creates a read-only data reference from the function body.

## Risks
With aggressive compile-time or link-time optimization, the function can be folded or inlined before BOLT sees it. If symbol visibility changes, BOLT may not treat it as an inline candidate.

## Test/Build Signals
Build success requires a visible `question()` definition for callers. Runtime behavior is observable through `printf` in `inlined.cpp`, which should print this exact question string.
