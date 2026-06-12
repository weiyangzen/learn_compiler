# Research: sources/llvm-project/libc/src/string/strtok_r.cpp

## Purpose
Implements the libc `strtok_r` entrypoint; it reentrant tokenizer using a caller-provided save pointer.

## Important APIs/Data Structures
- `strtok_r(char *__restrict src, const char *__restrict delimiter_string, char **__restrict saveptr) -> char *` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The tokenizer walks over delimiters, overwrites delimiter bytes with NUL when a token is found, and updates either static state or the caller-provided cursor for the next call.

## Dependencies
- local/support headers: `src/string/strtok_r.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/string_utils.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strtok_r` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The implementation assumes valid NUL-terminated inputs unless the specific API accepts bounded memory; invalid pointers or missing terminators can over-read.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 24; direct includes: 4; defined entrypoints: strtok_r.
