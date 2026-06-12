# Research: sources/llvm-project/flang-rt/unittests/Runtime/Format.cpp

## Purpose
Tests traversal and validation of Fortran FORMAT strings by the runtime format-control implementation.

## Important APIs/data structures
Defines `TestFormatContext`, derived from `IoErrorHandler` and `DefinedIoArgs`, with methods `Emit`, `AdvanceRecord`, `HandleRelativePosition`, `HandleAbsolutePosition`, `Report`, `mutableModes`, and `GetConnectionState`. Uses `FormatControl`, `DataEdit`, `MutableModes`, `ConnectionState`, and `ResultsTy`.

## Control flow
`FormatStringTraversal` feeds parameterized format strings through `GetNextDataEdit`, records emitted literals, slashes, positioning edits, and data-edit descriptors, then compares the collected sequence to expected results. Invalid-format tests create a control object and expect runtime death for parenthesis mismatch, missing precision, and missing width before digits.

## Dependencies
Depends on `CrashHandlerFixture`, runtime connection, format implementation, I/O error support, and standard string/vector/tuple/optional utilities.

## Integration points
Included in `RuntimeTests`; validates core parser/traversal behavior used by formatted external and internal I/O.

## Risks
Exact error-message matching in death tests is fragile. FORMAT repeat and colon behavior is stateful, so adding cases should preserve context reset between parameter rows.

## Test/build signals
Passes when traversal results match expected token sequences and malformed formats crash with expected diagnostics.
