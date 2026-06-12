# Research: sources/llvm-project/libc/src/string/memory_utils/op_riscv.h

## Purpose
Specializes generic memory comparison primitives for RISC-V targets.

## Important APIs/Data Structures
- Important types/templates/macros include: `cmp_is_expensive`.
- Include guard: `LLVM_LIBC_SRC_STRING_MEMORY_UTILS_OP_RISCV_H`.

## Control Flow
- The file supplies inline helpers selected by templates or target macros; callers compose them into higher-level libc entrypoints.

## Dependencies
- local/support headers: `src/__support/macros/attributes.h`, `src/__support/macros/config.h`, `src/__support/macros/properties/architectures.h`, `src/__support/common.h`, `src/string/memory_utils/op_generic.h`.

## Integration Points
- Used by higher-level inline memory/string implementations selected by architecture-specific headers and by libc entrypoints such as memset, bcmp, memcmp, memcpy, memmove, strlen, and strchr-family functions.
- The namespace and inline/template design allow the same source to instantiate differently under target feature macros.

## Risks
- These helpers intentionally perform unaligned, overlapping, or vector-width memory accesses in narrow patterns; changing size thresholds or alignment assumptions can introduce undefined behavior or performance regressions.

## Test/Build Signals
- Build signal comes from compiling target-specific instantiations for the relevant architecture and feature macros.
- Behavior signal should come from libc memory/string tests covering small sizes, alignment offsets, overlap cases, and large loop/tail boundaries.

## Source Facts
- source lines: 88; direct includes: 5.
