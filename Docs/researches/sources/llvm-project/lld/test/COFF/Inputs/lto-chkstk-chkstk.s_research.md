# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-chkstk-chkstk.s

## Purpose
Defines the `__chkstk` stack probing helper for LTO tests that generate or reference stack probes.

## Important APIs/Data Structures
Global symbol `__chkstk` with a single `ret` body.

## Control Flow
A link that needs stack probing resolves the helper to this object, avoiding dependency on a runtime library so the test can focus on lld/LTO behavior.

## Dependencies
Depends on COFF assembly and the MSVC x64 helper symbol name `__chkstk`.

## Integration Points
Paired with `lto-chkstk-foo.s` or LTO-generated code that needs a stack check helper.

## Risks
The symbol spelling is platform-specific. A leading underscore mismatch would produce unresolved helper diagnostics.

## Test/Build Signals
Expected signal is successful resolution of `__chkstk` and a link that does not pull an external runtime.

