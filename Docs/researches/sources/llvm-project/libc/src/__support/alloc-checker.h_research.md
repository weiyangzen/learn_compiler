# Research: sources/llvm-project/libc/src/__support/alloc-checker.h

## Purpose
This header provides `AllocChecker`, a small placement-new companion that records whether allocation succeeded, plus allocation helpers used by support containers.

## Important APIs/Data Structures
Important APIs/data structures include `LIBC_INLINE operator bool() const`, `LIBC_INLINE static void *alloc(size_t s, AllocChecker &ac)`, `LIBC_INLINE static void *aligned_alloc(size_t s, std::align_val_t align, AllocChecker &ac)`, `class AllocChecker`.

## Control Flow
Control flow is driven by the declared helpers and compile-time configuration in this file.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/func/aligned_alloc.h", "hdr/func/malloc.h"; libc support headers "src/__support/CPP/new.h", "src/__support/common.h", "src/__support/macros/config.h", "src/__support/macros/properties/os.h".

## Integration Points
Integration point is the `sources/llvm-project/libc/src/__support` support layer. Consumers include this file or depend on its CMake target to share the utility without duplicating platform or table logic.

## Risks
Risks: API contracts here are low-level and usually close to ABI, allocation, or constexpr table assumptions; type/layout changes can break downstream support code even when this file still compiles. Preprocessor branches also need coverage for the intended platform matrix.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
