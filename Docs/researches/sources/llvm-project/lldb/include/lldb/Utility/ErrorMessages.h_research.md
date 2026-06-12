# Research: sources/llvm-project/lldb/include/lldb/Utility/ErrorMessages.h

## Purpose
`ErrorMessages.h` declares LLDB utility conversion helpers for turning selected LLDB enum results into user-facing text.

## Important APIs/Data Structures
The file declares `std::string lldb_private::toString(lldb::ExpressionResults e)`. The source enum comes from LLDB enumerations and represents expression evaluation outcomes.

## Control Flow
Callers pass an `lldb::ExpressionResults` value to `toString`; the implementation is expected to map known enum cases to readable messages and provide a fallback for unknown values.

## Dependencies
It includes LLDB defines and enumerations plus `<string>`. There are no local classes or data members in this header.

## Integration Points
Expression evaluation code, command output, diagnostics, and logging can use this declaration to avoid duplicating expression-result text mappings.

## Risks
The main risk is enum drift: when new `ExpressionResults` values are added, the implementation must be updated to keep messages complete and accurate. Because this is a central stringification helper, inaccurate messages can mislead users about expression failures.

## Test/Build Signals
Compilation catches signature mismatches. Unit tests or command tests that evaluate expressions and compare result messages are the best behavioral signal, especially when new enum values are introduced.
