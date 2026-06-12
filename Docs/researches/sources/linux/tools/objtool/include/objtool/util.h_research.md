# Research: sources/linux/tools/objtool/include/objtool/util.h

## Purpose
Provides a small shared utility macro for checked `snprintf()` calls in objtool.

## Important APIs/Data Structures
- `snprintf_check(str, size, format, args...)` writes formatted data, reports libc errors via `ERROR_GLIBC()`, reports truncation via `ERROR()`, and returns zero on success or an error value on failure.

## Control Flow
Callers invoke the macro where formatted section/symbol names must fit fixed buffers. It calls `snprintf()`, checks negative return and length overflow, then normalizes success to `0`.

## Dependencies
Includes `objtool/warn.h` for diagnostics.

## Integration Points
Used in livepatch code to construct KLP section and symbol names safely, especially where truncation would create invalid ABI names.

## Risks
The macro embeds `format` in an error string; unusual format arguments can make diagnostics awkward. It is GNU-style variadic and tied to the codebase compiler assumptions.

## Test/Build Signals
Failures appear as objtool `snprintf` errors. Successful livepatch section/symbol creation validates expected buffer sizing.
