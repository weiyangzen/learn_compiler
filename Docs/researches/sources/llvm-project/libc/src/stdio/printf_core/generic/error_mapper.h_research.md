# Research: sources/llvm-project/libc/src/stdio/printf_core/generic/error_mapper.h

## Purpose

`generic/error_mapper.h` maps printf-core internal error codes to the small set of C standard errno values available on generic targets.

## Important APIs/data structures

The key API is `internal_error_to_errno(int internal_error)`. It recognizes already-positive system errors, `WRITE_OK`, file/null/allocation errors, integer/fixed/overflow errors, and asserts on unknown codes.

## Control flow

Callers pass an error value from `ErrorOr<size_t>` or a negated printf internal error. The mapper returns the system error unchanged when applicable, otherwise switches on the internal code and returns `0`, `EDOM`, or `ERANGE`.

## Dependencies

It depends on errno macros, printf core error constants, and the public `printf_core/error_mapper.h` interface.

## Integration points

The mapper is used by public printf wrappers before returning `-1` and setting `libc_errno`. It is the generic counterpart to the Linux mapper.

## Risks

Risks include losing diagnostic specificity because several internal failures collapse to `EDOM`, and assertion-only handling of unexpected codes.

## Test/build signals

Build signals are target selection of the generic mapper. Test signals include forced write, allocation, null `%n`, conversion, and overflow errors producing the documented generic errno values.
