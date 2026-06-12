# Research: sources/llvm-project/libc/src/string/memory_utils/riscv/inline_memcpy.h

## Purpose
Provides the RISC-V inline implementation selector/body for `memcpy` memory or string operations.

## Important APIs/Data Structures
- Important inline helpers include: `inline_memcpy_riscv`, `inline_memcpy_aligned_access_64bit`, `inline_memcpy_aligned_access_32bit`.
- Include guard: `LIBC_SRC_STRING_MEMORY_UTILS_RISCV_INLINE_MEMCPY_H`.

## Control Flow
- RISC-V dispatch chooses 64-bit or 32-bit aligned-access helpers at preprocessing time.

## Dependencies
- local/support headers: `src/__support/macros/attributes.h`, `src/__support/macros/config.h`, `src/__support/macros/properties/architectures.h`, `src/string/memory_utils/generic/aligned_access.h`, `src/string/memory_utils/utils.h`; system/toolchain headers: `stddef.h`.

## Integration Points
- Used by higher-level inline memory/string implementations selected by architecture-specific headers and by libc entrypoints such as memset, bcmp, memcmp, memcpy, memmove, strlen, and strchr-family functions.
- The namespace and inline/template design allow the same source to instantiate differently under target feature macros.

## Risks
- These helpers intentionally perform unaligned, overlapping, or vector-width memory accesses in narrow patterns; changing size thresholds or alignment assumptions can introduce undefined behavior or performance regressions.

## Test/Build Signals
- Build signal comes from compiling target-specific instantiations for the relevant architecture and feature macros.
- Behavior signal should come from libc memory/string tests covering small sizes, alignment offsets, overlap cases, and large loop/tail boundaries.

## Source Facts
- source lines: 34; direct includes: 6.
