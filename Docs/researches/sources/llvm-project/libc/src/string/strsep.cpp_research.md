# Research: sources/llvm-project/libc/src/string/strsep.cpp

## Purpose
Implements the libc `strsep` entrypoint; it tokenizes by replacing delimiters with NUL and updating the caller-owned cursor.

## Important APIs/Data Structures
- `strsep(char **__restrict stringp, const char *__restrict delim) -> char *` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The tokenizer walks over delimiters, overwrites delimiter bytes with NUL when a token is found, and updates either static state or the caller-provided cursor for the next call.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/strsep.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/string_utils.h`, `src/__support/common.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strsep` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The implementation assumes valid NUL-terminated inputs unless the specific API accepts bounded memory; invalid pointers or missing terminators can over-read.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 28; direct includes: 5; defined entrypoints: strsep.
