# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-chkstk-foo.s

## Purpose
Defines a trivial `foo` function for LTO stack-probe tests, giving the link a normal user symbol alongside the `__chkstk` helper.

## Important APIs/Data Structures
Global `foo` label with `ret`.

## Control Flow
The object contributes a simple callable function; the parent test can reference it while separately validating stack-probe helper resolution.

## Dependencies
Depends on COFF assembly and target-compatible return instruction encoding.

## Integration Points
Used with `lto-chkstk-chkstk.s` in tests that link LTO output plus regular assembly objects.

## Risks
The body is intentionally minimal. Adding stack usage here could conflate this fixture with the stack-probe generation being tested elsewhere.

## Test/Build Signals
Tests should show `foo` resolved and linked, with any stack-probe behavior attributed to the LTO input rather than this object.

