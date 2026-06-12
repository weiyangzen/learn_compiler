# Research: sources/llvm-project/libc/src/string/memory_utils/x86_64/inline_memcpy.h

## Purpose
Provides the x86_64 inline implementation selector/body for `memcpy` memory or string operations.

## Important APIs/Data Structures
- Important inline helpers include: `inline_memcpy_x86_sse2_ge64`, `inline_memcpy_x86_avx_ge64`, `inline_memcpy_prefetch`, `inline_memcpy_x86_sse2_ge64_sw_prefetching`, `inline_memcpy_x86_avx_ge64_sw_prefetching`, `inline_memcpy_x86`, `inline_memcpy_x86_maybe_interpose_repmovsb`.
- Include guard: `LLVM_LIBC_SRC_STRING_MEMORY_UTILS_X86_64_INLINE_MEMCPY_H`.

## Control Flow
- Compile-time dispatch uses `if constexpr` and template size/type parameters so unused paths disappear after instantiation.
- Block helpers follow a common pattern: process fixed-size blocks, then handle the overlapping tail for the final bytes.
- Head/tail helpers cover short ranges by operating at the beginning and at `count - SIZE`, intentionally allowing overlap.
- x86 dispatch chooses AVX-512, AVX2, or SSE2/SSE4 paths through compile-time feature macros.

## Dependencies
- local/support headers: `hdr/stdint_proxy.h`, `src/__support/macros/attributes.h`, `src/__support/macros/is_defined.h`, `src/__support/macros/optimization.h`, `src/string/memory_utils/op_builtin.h`, `src/string/memory_utils/op_x86.h`, `src/string/memory_utils/utils.h`; system/toolchain headers: `stddef.h`.

## Integration Points
- Used by higher-level inline memory/string implementations selected by architecture-specific headers and by libc entrypoints such as memset, bcmp, memcmp, memcpy, memmove, strlen, and strchr-family functions.
- The namespace and inline/template design allow the same source to instantiate differently under target feature macros.

## Risks
- These helpers intentionally perform unaligned, overlapping, or vector-width memory accesses in narrow patterns; changing size thresholds or alignment assumptions can introduce undefined behavior or performance regressions.

## Test/Build Signals
- Build signal comes from compiling target-specific instantiations for the relevant architecture and feature macros.
- Behavior signal should come from libc memory/string tests covering small sizes, alignment offsets, overlap cases, and large loop/tail boundaries.

## Source Facts
- source lines: 261; direct includes: 8.
