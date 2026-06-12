# Research: sources/llvm-project/libcxxabi/test/catch_class_03.pass.cpp

## Purpose

This test checks exception handler pointer adjustment through multiple non-virtual base subobjects and ensures ambiguous base handlers do not match. It targets correctness of `adjustedPtr` for class exceptions.

## Important APIs and Data Structures

The hierarchy is `A : C1, C2`, with both `C1` and `C2` deriving from `B`. Each class has a static live count and a unique `id_` value, making it possible to identify the exact subobject caught.

## Control Flow

`f1` throws `A(5)` after checking all subobject ids. `f2` catches `const A&` and rethrows. `f3` confirms `const B&` is ambiguous and instead catches `const C1&`. `f4` repeats the ambiguity check and catches `const C2&`. `main` catches the final rethrow with `...` and verifies all counts are zero.

## Dependencies

The file depends on C++ exceptions, multiple inheritance layout, RTTI/typeinfo emitted for handlers, and diagnostics suppression via `-Wno-exceptions`.

## Integration Points

It probes libcxxabi class matching for unambiguous base selection, ambiguous base rejection, reference handler address adjustment, and rethrow state across nested handlers.

## Risks

Treating duplicate `B` bases as catchable would accept an invalid handler. Miscomputing offsets would pass the wrong subobject to `C1` or `C2` handlers and trip id assertions.

## Test and Build Signals

The test is disabled without exceptions. Passing requires the `B` handlers to be skipped where marked ambiguous, the `C1`/`C2` ids to match, and all live counters to return to zero.
