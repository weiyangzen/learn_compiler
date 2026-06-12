# Research: sources/llvm-project/lld/test/COFF/Inputs/failmismatch1.ll

## Purpose
Provides one side of a `/FAILIFMISMATCH` conflict test.

## Important APIs/Data Structures
Defines C++-mangled `?f@@YAHXZ` and `!llvm.linker.options` containing `/FAILIFMISMATCH:"TEST=1"`, plus module flags and clang ident metadata.

## Control Flow
Compilation embeds the fail-if-mismatch directive; linking with a conflicting object should produce a diagnostic.

## Dependencies
Depends on LLVM IR metadata lowering to COFF directives.

## Integration Points
Used with `failmismatch2.ll` to test detection and reporting of mismatched key/value directives.

## Risks
Changing `TEST=1` or the function name can remove the conflict or unresolved-symbol path expected by tests.

## Test/Build Signals
Signals include IR compilation and linker error mentioning conflicting fail-if-mismatch values.
