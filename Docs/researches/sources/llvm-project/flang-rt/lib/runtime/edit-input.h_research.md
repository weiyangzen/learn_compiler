# Research: sources/llvm-project/flang-rt/lib/runtime/edit-input.h

## Purpose
Declares formatted input editing routines used by runtime descriptor I/O and scalar I/O paths.

## Important APIs/data structures
Declares `EditIntegerInput`, template `EditRealInput<KIND>`, `EditLogicalInput`, and template `EditCharacterInput<CHAR>`. It also provides extern template declarations for real kinds 2, 3, 4, 8, 10, and 16, and character kinds `char`, `char16_t`, and `char32_t`.

## Control flow
The header contains declarations only. Compile-time control is via template instantiation for real and character kinds, with implementation in `edit-input.cpp`.

## Dependencies
Includes `format.h`, `io-stmt.h`, and decimal conversion headers. The signatures depend on `IoStatementState`, `DataEdit`, and destination storage pointers.

## Integration points
Included by `descriptor-io.cpp` and other formatted input code. It is the boundary between I/O statement parsing and type-specific input conversion.

## Risks
Extern template declarations must match implementation instantiations and supported kind sets. Callers pass raw destination pointers, so kind and storage size must agree with the edit routine selected.

## Test/build signals
Build signal is successful linking of all declared template instantiations. Behavioral coverage is in `edit-input.cpp` tests for integer, real, logical, and character input. No local build or test was run for this research note.
