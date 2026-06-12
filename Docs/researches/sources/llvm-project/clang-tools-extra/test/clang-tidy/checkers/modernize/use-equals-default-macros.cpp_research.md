# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-default-macros.cpp

## Purpose
This macro-focused test verifies that `modernize-use-equals-default` can diagnose a trivial constructor generated through a macro when `IgnoreMacros` is disabled.

## Important APIs/Data Structures
`STRUCT_WITH_DEFAULT` expands to a struct with an empty default constructor. The macro instantiation is the check target.

## Control Flow
The `RUN` command enables `modernize-use-equals-default.IgnoreMacros: false`. The expected output includes a warning at the macro expansion site and a note pointing back to the macro definition.

## Dependencies
The test depends on clang-tidy macro source-location tracking and the FileCheck diagnostic matching used by `%check_clang_tidy`.

## Integration Points
It integrates with the check's macro-policy option and Clang's expansion/spelling location reporting.

## Risks
Macro-generated code can produce unsafe or non-local fixes. This test focuses on diagnostics and location notes rather than verifying a text replacement.

## Test/Build Signals
Passing requires the warning for the expanded constructor plus the macro-definition note.
