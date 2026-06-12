# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/endianness.h

## Purpose
Provides a small portability header that normalizes host byte order detection for unit tests by defining `_YUGA_LITTLE_ENDIAN` and `_YUGA_BIG_ENDIAN`.

## Important APIs/Data Structures
Exports only preprocessor macros guarded by `ENDIANNESS_H`. It includes platform endian headers for Solaris, BSD/minix, OpenBSD, and Linux, and also uses compiler-defined `__BIG_ENDIAN__` or `__LITTLE_ENDIAN__` on Apple/Mach and ellcc targets.

## Control Flow
Preprocessor branches select one platform family, include its endian header, compare that platform's byte-order macro against big/little constants, and define the two `_YUGA_*` flags. A final preprocessor check emits `#error Unable to determine endian` if neither pair was produced.

## Dependencies
Depends on platform C library headers such as `<sys/byteorder.h>`, `<sys/endian.h>`, `<machine/endian.h>`, or `<endian.h>`, plus conventional byte-order macro names. It has no runtime dependencies and no lit directives because it is included by other tests.

## Integration Points
Included by compiler-rt unit tests that need byte-order predicates; integration is preprocessor-only and failures occur during compilation of including tests.

## Risks
The header explicitly does not handle middle-endian systems. New platforms can fail at preprocessing time if they lack the expected macros or if a platform branch defines only one of the two `_YUGA_*` flags.

## Test/Build Signals
No standalone `RUN:` command; validation occurs when including tests preprocess and compile this header.
