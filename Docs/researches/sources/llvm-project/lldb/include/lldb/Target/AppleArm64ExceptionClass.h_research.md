# Research: sources/llvm-project/lldb/include/lldb/Target/AppleArm64ExceptionClass.h

## Purpose
`AppleArm64ExceptionClass.h` exposes a typed representation of Apple arm64 exception classes and helpers to decode and format them from an ESR value.

## Important APIs/Data Structures
`enum class AppleArm64ExceptionClass : unsigned` is generated from `AppleArm64ExceptionClass.def`. `getAppleArm64ExceptionClass(uint32_t esr)` extracts bits 31:26 from an Exception Syndrome Register. `toString(AppleArm64ExceptionClass EC)` maps known enum values back to symbolic names and returns `"Unknown Exception Class"` for unmatched values.

## Control Flow
The header uses the `.def` file twice. The first inclusion expands macro entries into enum enumerators. The second inclusion expands them into `switch` cases in `toString`. Decoding is a direct shift of the ESR value, with no validation beyond the caller's later `toString` handling.

## Dependencies
It depends on `<cstdint>` and the local `.def` file. It has no direct process or target dependencies.

## Integration Points
This helper is suitable for stop-reason decoding, crash diagnostics, exception reports, and any Apple arm64 code that needs a stable symbolic name for ESR exception-class bits.

## Risks
`getAppleArm64ExceptionClass` accepts any `uint32_t`; unknown values are representable after `static_cast` and only become visible when formatted. Consumers that switch on the enum must still provide a default path if they accept arbitrary ESR values.

## Test/Build Signals
Compilation verifies that every `.def` entry is valid in both enum and switch contexts. Unit-style tests should feed ESR values with exception classes shifted into bits 31:26 and assert both decoded enum values and `toString` output.
