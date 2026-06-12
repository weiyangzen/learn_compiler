# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnhandledCodePathsCheck.h

## Purpose
Declares the check for uncovered switch and else-if control paths.

## Important APIs/data structures
Exposes `WarnOnMissingElse`, `storeOptions`, `registerMatchers`, `check`, and private helpers for switch cases with and without defaults.

## Control flow
Construction loads `WarnOnMissingElse` with a default of false, because the implementation treats missing final else diagnostics as optional.

## Dependencies
Depends on clang-tidy base APIs and AST statement declarations referenced in helper signatures.

## Integration points
Included by the implementation; factory registration is not in the listed files.

## Risks
The header fixes the option name and default; changing default behavior would affect existing configurations.

## Test/build signals
Compile checks validate helper signatures; runtime tests should verify option storage and diagnostics.

## Additional scope note
The private switch helpers make this header more than a thin declaration: they expose the implementation split between degenerate switches, switches with defaults, and switches missing defaults, which should guide focused tests.
