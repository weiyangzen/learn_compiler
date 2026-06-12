# Research: sources/llvm-project/libc/src/stdio/generic/perror.cpp

## Purpose
This generic stdio implementation writes the current `libc_errno` message to `stderr` with an optional prefix.

## Important APIs/Data Structures
- Exports `LLVM_LIBC_FUNCTION` for `perror`.
- Uses `get_error_string`, `cpp::string_view`, locked `stderr`, and `File::write_unlocked` helpers.
- Uses public stdio headers and LLVM libc namespace/configuration macros.

## Control Flow
It normalizes null prefix, locks stderr, writes prefix/separator/message/newline, records write errors, and unlocks.

## Dependencies
It depends on the matching public stdio header, `src/__support/File/file.h` where stream access is needed, FILE type headers, errno support for error-reporting paths, and printf/scanf core helpers for formatted I/O.

## Integration Points
The generic stdio CMake file selects this implementation when the target OS does not provide a more specific entrypoint. It interoperates with streams created by `fopen`, `fdopen`, `fopencookie`, and platform standard stream definitions.

## Risks
The implementation generally assumes `FILE *` points to an LLVM libc `File` object. Null or foreign streams are not consistently checked. Size multiplication, varargs ABI handling, EOF/error distinction, and public return-value conformance are the main behavior-sensitive areas depending on the entrypoint.

## Test/Build Signals
Tests should exercise success and failure paths for `perror`, including errno propagation where applicable, EOF or partial-transfer behavior, and locked/unlocked variants. Build coverage should confirm the generic target links with the selected platform `File` implementation.
