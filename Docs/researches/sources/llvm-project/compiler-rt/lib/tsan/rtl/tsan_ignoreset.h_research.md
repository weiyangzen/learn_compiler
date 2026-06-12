# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_ignoreset.h

## Purpose
Declares `IgnoreSet`, a small bounded container of stack traces for TSan ignore state.

## Important APIs/Data Structures
Public API consists of constructor, `Add`, `Reset`, `Size`, and `At`; private storage is `stacks_[16]` plus `size_`.

## Control Flow
No standalone flow beyond container operations implemented in `tsan_ignoreset.cpp`.

## Dependencies
Depends on `tsan_defs.h` for `StackID`, `uptr`, and checks.

## Integration Points
Included by TSan runtime/reporting code that needs to attach ignore-origin stack traces to diagnostics.

## Risks
The bounded size is part of the report fidelity tradeoff; callers should not expect all ignored stacks to be retained.

## Test/Build Signals
Build signal is inclusion and linkage with `tsan_ignoreset.cpp`; runtime signal is stable bounded storage behavior.
