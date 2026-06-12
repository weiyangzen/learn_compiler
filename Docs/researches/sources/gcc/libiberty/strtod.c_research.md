# Research: sources/gcc/libiberty/strtod.c

## Purpose
Provides a limited `strtod` substitute for hosts that have `atof` but not a complete `strtod`, primarily so callers can still obtain an `endptr`.

## Important APIs/Data Structures
Public API: `double strtod (char *str, char **ptr)`. It uses `safe-ctype.h` macros and delegates numeric conversion itself to external `atof`.

## Control Flow
If `ptr` is null, the function simply returns `atof(str)`. Otherwise it manually scans the input to locate the end of a supported token: leading space, optional sign, `INF`/`INFINITY`, `NAN`/`NAN(...)`, or a decimal number with optional exponent. Once it computes the stopping point it stores that in `*ptr` and still lets `atof` produce the numeric value. Inputs that do not begin with one of the supported forms set `*ptr = str` and return `0.0`.

## Dependencies
Includes `ansidecl.h` and `safe-ctype.h`, and depends on external `atof`.

## Integration Points
The implementation is a stopgap portability layer for clients that need some `endptr` behavior without dragging in a full floating-point parser.

## Risks
The file itself warns that testing has historically been weak. It only understands a subset of modern `strtod` syntax: no hexadecimal floats, no locale handling, and no special rounding/error reporting beyond what `atof` does. Because parsing and conversion are split, `*ptr` semantics can drift from whatever the host `atof` actually accepts.

## Test/Build Signals
There is no dedicated testsuite in the provided list. The only explicit quality signal is the cautionary disclaimer in the source comment.
