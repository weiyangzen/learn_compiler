# Research: sources/llvm-project/libc/src/string/memory_utils/x86_64/inline_strlen.h

## Purpose
Provides the x86_64 inline implementation selector/body for `strlen` memory or string operations.

## Important APIs/Data Structures
- Visible declarations include: `template <typename Vector, typename Mask> LIBC_NO_SANITIZE_OOB_ACCESS LIBC_INLINE static Mask compare_and_mask(const Vector *block_ptr, char c);`.
- Important inline helpers include: `compare_and_mask`, `string_length_vector`, `calculate_find_first_character_return`, `find_first_character_vector`, `string_length`, `find_first_character`.
- Include guard: `LLVM_LIBC_SRC_STRING_MEMORY_UTILS_X86_64_INLINE_STRLEN_H`.

## Control Flow
- x86 dispatch chooses AVX-512, AVX2, or SSE2/SSE4 paths through compile-time feature macros.
- Vector strlen aligns the starting address backward, masks off bytes before the true pointer, then scans vector blocks until a zero-byte mask is found.

## Dependencies
- local/support headers: `src/__support/CPP/bit.h`; system/toolchain headers: `immintrin.h`, `stddef.h`.

## Integration Points
- Used by higher-level inline memory/string implementations selected by architecture-specific headers and by libc entrypoints such as memset, bcmp, memcmp, memcpy, memmove, strlen, and strchr-family functions.
- The namespace and inline/template design allow the same source to instantiate differently under target feature macros.

## Risks
- These helpers intentionally perform unaligned, overlapping, or vector-width memory accesses in narrow patterns; changing size thresholds or alignment assumptions can introduce undefined behavior or performance regressions.
- Some vector scans are annotated to suppress out-of-bounds sanitizer checks, so boundary reasoning must be preserved carefully.

## Test/Build Signals
- Build signal comes from compiling target-specific instantiations for the relevant architecture and feature macros.
- Behavior signal should come from libc memory/string tests covering small sizes, alignment offsets, overlap cases, and large loop/tail boundaries.

## Source Facts
- source lines: 187; direct includes: 3.
