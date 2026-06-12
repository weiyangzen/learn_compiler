# Research: sources/llvm-project/libc/src/string/memory_utils/op_generic.h

## Purpose
Defines target-independent typed load/store, memset, memmove, bcmp, and memcmp building blocks used to compose libc memory routines.

## Important APIs/Data Structures
- Visible declarations include: `template <typename T> LIBC_INLINE bool eq(CPtr p1, CPtr p2, size_t offset);`; `template <typename T> LIBC_INLINE uint32_t neq(CPtr p1, CPtr p2, size_t offset);`; `template <typename T> LIBC_INLINE MemcmpReturnType cmp(CPtr p1, CPtr p2, size_t offset);`.
- Important types/templates/macros include: `alignas`, `is_scalar`, `is_vector`, `is_array`, `to`, `array_size`, `Memset`, `MemsetSequence`, `Memmove`, `cmp_is_expensive`.
- Important inline helpers include: `block`, `tail`, `head_tail`, `loop_and_tail_offset`, `loop_and_tail`, `align_forward`, `align_backward`, `loop_and_tail_forward`, `loop_and_tail_backward`, `load`.
- Include guard: `LLVM_LIBC_SRC_STRING_MEMORY_UTILS_OP_GENERIC_H`.

## Control Flow
- Compile-time dispatch uses `if constexpr` and template size/type parameters so unused paths disappear after instantiation.
- Block helpers follow a common pattern: process fixed-size blocks, then handle the overlapping tail for the final bytes.
- Head/tail helpers cover short ranges by operating at the beginning and at `count - SIZE`, intentionally allowing overlap.
- Contains compile-time assertions that enforce supported sizes, types, or platform assumptions.

## Dependencies
- local/support headers: `hdr/stdint_proxy.h`, `src/__support/CPP/array.h`, `src/__support/CPP/type_traits.h`, `src/__support/common.h`, `src/__support/endian_internal.h`, `src/__support/macros/attributes.h`, `src/__support/macros/config.h`, `src/__support/macros/optimization.h`, `src/__support/macros/properties/compiler.h`, `src/__support/macros/properties/types.h`, ....

## Integration Points
- Used by higher-level inline memory/string implementations selected by architecture-specific headers and by libc entrypoints such as memset, bcmp, memcmp, memcpy, memmove, strlen, and strchr-family functions.
- The namespace and inline/template design allow the same source to instantiate differently under target feature macros.

## Risks
- These helpers intentionally perform unaligned, overlapping, or vector-width memory accesses in narrow patterns; changing size thresholds or alignment assumptions can introduce undefined behavior or performance regressions.

## Test/Build Signals
- Build signal comes from compiling target-specific instantiations for the relevant architecture and feature macros.
- Behavior signal should come from libc memory/string tests covering small sizes, alignment offsets, overlap cases, and large loop/tail boundaries.

## Source Facts
- source lines: 608; direct includes: 12.
