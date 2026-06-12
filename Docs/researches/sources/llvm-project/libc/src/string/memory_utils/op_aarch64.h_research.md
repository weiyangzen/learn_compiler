# Research: sources/llvm-project/libc/src/string/memory_utils/op_aarch64.h

## Purpose
Specializes memory primitives for AArch64, including NEON bcmp and zero-by-cache-line support when available.

## Important APIs/Data Structures
- Important types/templates/macros include: `BzeroCacheLine`, `Bcmp`, `cmp_is_expensive`, `is_vector`.
- Important inline helpers include: `block`, `loop_and_tail`, `hasZva`, `tail`, `head_tail`.
- Include guard: `LLVM_LIBC_SRC_STRING_MEMORY_UTILS_OP_AARCH64_H`.

## Control Flow
- Compile-time dispatch uses `if constexpr` and template size/type parameters so unused paths disappear after instantiation.
- Block helpers follow a common pattern: process fixed-size blocks, then handle the overlapping tail for the final bytes.
- Head/tail helpers cover short ranges by operating at the beginning and at `count - SIZE`, intentionally allowing overlap.
- AArch64 zeroing can issue `dc zva` for aligned cache-line zero blocks, then falls back to a generic tail store.
- Contains compile-time assertions that enforce supported sizes, types, or platform assumptions.

## Dependencies
- local/support headers: `src/__support/macros/attributes.h`, `src/__support/macros/config.h`, `src/__support/macros/is_defined.h`, `src/__support/macros/properties/architectures.h`, `src/__support/CPP/type_traits.h`, `src/__support/common.h`, `src/string/memory_utils/op_generic.h`; system/toolchain headers: `arm_neon.h`.

## Integration Points
- Used by higher-level inline memory/string implementations selected by architecture-specific headers and by libc entrypoints such as memset, bcmp, memcmp, memcpy, memmove, strlen, and strchr-family functions.
- The namespace and inline/template design allow the same source to instantiate differently under target feature macros.

## Risks
- These helpers intentionally perform unaligned, overlapping, or vector-width memory accesses in narrow patterns; changing size thresholds or alignment assumptions can introduce undefined behavior or performance regressions.
- Inline assembly and target intrinsics are compiler- and architecture-sensitive.

## Test/Build Signals
- Build signal comes from compiling target-specific instantiations for the relevant architecture and feature macros.
- Behavior signal should come from libc memory/string tests covering small sizes, alignment offsets, overlap cases, and large loop/tail boundaries.

## Source Facts
- source lines: 278; direct includes: 8.
