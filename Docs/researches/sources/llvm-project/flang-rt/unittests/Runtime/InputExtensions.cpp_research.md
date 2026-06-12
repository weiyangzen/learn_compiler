# Research: sources/llvm-project/flang-rt/unittests/Runtime/InputExtensions.cpp

## Purpose
Tests runtime list-directed/formatted input extension behavior for separators embedded in fields for floating, integer, and logical input.

## Important APIs/data structures
Defines `InputExtensionTests` using `CrashHandlerFixture`. Uses I/O API calls such as internal input setup and input item transfer, descriptors for scalar values, and small expected-value tables.

## Control flow
Each test sets up input containing separator characters inside an input field, reads the field through runtime I/O APIs into a scalar descriptor, ends the statement, and checks that the parsed value matches the extension behavior for the target type.

## Dependencies
Depends on crash fixture, runtime descriptor internals, public I/O API, GoogleTest, and standard array/tuple/string utilities.

## Integration points
Included in `RuntimeTests`; covers extension parsing behavior that feeds into the same input machinery used by external and internal formatted reads.

## Risks
Input extension rules can be dialect-sensitive, and small parsing changes may affect compatibility. Tests focus on three type categories and do not cover every locale or kind combination.

## Test/build signals
Passes when parsing accepts separators in the tested fields and produces the expected floating, integer, or logical values without runtime errors.
