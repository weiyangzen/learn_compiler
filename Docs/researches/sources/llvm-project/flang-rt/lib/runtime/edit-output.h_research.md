# Research: sources/llvm-project/flang-rt/lib/runtime/edit-output.h

## Purpose
Declares the runtime output-editing interface used by formatted and list-directed Fortran I/O. It provides the type-specialized hooks that convert intrinsic scalar values to emitted text.

## Important APIs/Data Structures
The main declarations are `EditIntegerOutput<KIND>`, `RealOutputEditingBase`, `RealOutputEditing<KIND>`, `ListDirectedLogicalOutput`, `EditLogicalOutput`, `ListDirectedCharacterOutput<CHAR>`, and `EditCharacterOutput<CHAR>`. `RealOutputEditing<KIND>` stores an `IoStatementState`, a real value pointer, a `decimal::DecimalConversionFlags`, and a per-kind decimal conversion mode.

## Control Flow
The header defines the class shape for real editing and exposes methods for E/D, F, G, list-directed, and hexadecimal EX output. Callers construct `RealOutputEditing<KIND>` with statement state, value address, flags, and conversion mode, then call `Edit` or a specific editing method using the parsed `DataEdit`.

## Dependencies
Includes runtime format and I/O statement headers, `uint128`, and `flang/Decimal/decimal.h`. It assumes kind-to-C++ type mapping and emit behavior supplied by surrounding runtime headers.

## Integration Points
This header is used by `edit-output.cpp`, `io-api-minimal.cpp`, `io-api.cpp`, and descriptor I/O code. The explicit extern template declarations form an ABI/build boundary that prevents duplicate heavy template instantiation.

## Risks
The public declarations are part of the runtime's internal I/O ABI. Changing signatures, supported kind instantiations, or class layout can break output paths across full, minimal, and GPU/server builds.

## Test/Build Signals
A successful runtime build must match every extern template declaration with an implementation instantiation. Behavioral tests should exercise every declared scalar category and all real edit paths.
