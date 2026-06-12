# Research: sources/linux/include/linux/errname.h

## Purpose
Declares optional symbolic errno-name lookup for diagnostics.

## Important APIs/Data Structures
The only API is `errname(int err)`, returning a string when `CONFIG_SYMBOLIC_ERRNAME` is enabled and `NULL` otherwise.

## Control Flow
Diagnostic code calls `errname()` to map an errno number to a symbolic name. Disabled builds inline the call to `NULL`.

## Dependencies
Includes `linux/stddef.h` for `NULL`.

## Integration Points
Used by logging and debugging paths that can improve readability when symbolic errno support is present.

## Risks
Callers must handle `NULL` in disabled configs or unknown errno cases.

## Test/Build Signals
Signals include builds with and without `CONFIG_SYMBOLIC_ERRNAME` and logging paths that gracefully fall back when no symbolic name is available.
