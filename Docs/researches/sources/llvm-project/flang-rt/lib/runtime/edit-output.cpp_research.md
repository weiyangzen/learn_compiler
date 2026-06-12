# Research: sources/llvm-project/flang-rt/lib/runtime/edit-output.cpp

## Purpose
Implements the formatted and list-directed output editing routines declared in `edit-output.h`. This is the runtime path that turns Fortran scalar integer, real, logical, and character values into bytes emitted through an `IoStatementState`.

## Important APIs/Data Structures
Key entry points include `EditIntegerOutput<KIND>`, `RealOutputEditingBase::FormatExponent`, `RealOutputEditing<KIND>::Edit*Output`, `ListDirectedLogicalOutput`, `EditLogicalOutput`, `ListDirectedCharacterOutput`, and `EditCharacterOutput`. The code consumes `DataEdit`, `IoStatementState`, decimal conversion results, and `common::UnsignedInt128`/kind-specific C++ scalar types. Explicit template instantiations cover integer kinds 1/2/4/8/16, real kinds including 10 and optional 16, and character kinds 1/2/4.

## Control Flow
Integer output selects BOZ or signed decimal formatting, computes sign/prefix/zero-fill/field width, and emits overflow asterisks when the result cannot fit. Real output converts values through `decimal::ConvertToDecimal`, then routes by edit descriptor: E/D/EN/ES, F, G via `EditForGOutput`, list-directed, or hexadecimal EX. Logical and character paths implement field width, quoting/doubling for list-directed strings, and UTF-aware encoded emission.

## Dependencies
Depends on `edit-output.h`, encoded output helpers, UTF utilities, `flang/Common/real.h`, decimal conversion, and formatting state from the runtime I/O layer.

## Integration Points
Called by `io-api-minimal.cpp` and descriptor I/O output paths through the public I/O API. It is tightly coupled to `FormatControl`/`DataEdit` interpretation and to `IoStatementState::Emit`/spacing behavior.

## Risks
Real formatting is sensitive to rounding, exponent width, decimal comma mode, signed zero, NaN/Inf spelling, and overflow fill. Character output must preserve kind-width and UTF semantics. Small changes can cause broad Fortran conformance regressions.

## Test/Build Signals
Build coverage comes from template instantiation for all supported kinds. Useful tests are formatted WRITE/PRINT cases for I/F/E/D/G/EX/BOZ/L/A descriptors, list-directed quoting, UTF characters, NaN/Inf, negative zero, and too-small field widths.
