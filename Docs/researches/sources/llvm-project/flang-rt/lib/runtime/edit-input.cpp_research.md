# Research: sources/llvm-project/flang-rt/lib/runtime/edit-input.cpp

## Purpose
Implements formatted, list-directed, namelist, and delimited input editing for integer, BOZ, real, logical, and character values.

## Important APIs/data structures
Exports `EditIntegerInput`, template `EditRealInput<KIND>`, `EditCommonRealInput`, `EditLogicalInput`, and template `EditCharacterInput<CHAR>`. Important helpers include `EditBOZInput`, `ScanNumericPrefix`, `ScanRealInput`, `RaiseFPExceptions`, `TryFastPathRealDecimalInput`, `EditDelimitedCharacterInput`, and `EditListDirectedCharacterInput`. Uses `IoStatementState`, `DataEdit`, decimal conversion types, and UTF helpers.

## Control flow
Integer input reads the field, handles signs and BOZ forms, validates separators for list-directed input, and stores by kind/signedness. Real input scans a numeric prefix, recognizes decimal/exponent/special forms, uses a fast decimal conversion path when possible, falls back to general decimal conversion, and raises floating exceptions. Logical input accepts Fortran logical spellings. Character input distinguishes explicit width, delimited, list-directed, and namelist forms, decodes character kinds, pads/truncates destination storage, and manages separators.

## Dependencies
Includes `edit-input.h`, namelist state, UTF conversion, optional, real/decimal helpers, uint128, freestanding tools, `<algorithm>`, and `<cfenv>`.

## Integration points
Called by `descriptor-io.cpp` formatted input paths and scalar I/O lowering. It works with the I/O statement state for field acquisition, separator handling, record advancement, and error reporting.

## Risks
Input grammar is highly nuanced: null values, repetition, signs, BOZ width, decimal comma/point modes, special IEEE values, field width, and namelist termination all interact. Floating exception behavior and fast-path decimal conversion must match fallback results. Character delimiter escaping and UTF width handling are common bug sources.

## Test/build signals
Tests should cover integer/BOZ by kind, signed and unsigned input, all real kinds, NaN/Inf, decimal modes, list-directed separators/nulls, namelist early termination, logical abbreviations, delimited strings, UTF character kinds, and floating exceptions. No local build or test was run for this research note.
