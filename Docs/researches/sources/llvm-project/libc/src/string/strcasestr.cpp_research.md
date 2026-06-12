# Research: sources/llvm-project/libc/src/string/strcasestr.cpp

## Purpose
Implements the libc `strcasestr` entrypoint; it searches for a needle in a haystack with case-insensitive character comparison.

## Important APIs/Data Structures
- `strcasestr(const char *haystack, const char *needle) -> char *` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_strstr`.

## Control Flow
- The function performs null checks where required, converts inputs to unsigned byte/string views, and delegates the core scan/copy/compare loop to inline memory/string utility helpers.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/strcasestr.h`, `src/__support/common.h`, `src/__support/ctype_utils.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/memory_utils/inline_strstr.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strcasestr` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The implementation assumes valid NUL-terminated inputs unless the specific API accepts bounded memory; invalid pointers or missing terminators can over-read.
- Case folding is byte-oriented in these sources; locale-sensitive expectations are a compatibility risk for callers expecting richer collation.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 33; direct includes: 6; defined entrypoints: strcasestr.
