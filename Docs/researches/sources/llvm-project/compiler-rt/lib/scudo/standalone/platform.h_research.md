# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/platform.h

## Purpose
`platform.h` centralizes compile-time platform, architecture, word-size, alignment, MTE, mmap-range, and cache-line constants for Scudo.

## Important APIs/data structures
It defines `SCUDO_LINUX`, `SCUDO_ANDROID`, `SCUDO_FUCHSIA`, `SCUDO_TRUSTY`, `SCUDO_RISCV64`, `SCUDO_WORDSIZE`, `FIRST_32_SECOND_64`, `SCUDO_CAN_USE_PRIMARY64`, `SCUDO_CAN_USE_MTE`, `SCUDO_ENABLE_HOOKS`, `SCUDO_MIN_ALIGNMENT_LOG`, `SCUDO_MMAP_RANGE_SIZE`, `SCUDO_CACHE_LINE_SIZE`, and `SCUDO_POINTER_FORMAT_LENGTH`.

## Control flow
All logic is preprocessor-time. Android may derive `SCUDO_PAGE_SIZE` from `PAGE_SIZE`. AArch64 gets a larger mmap range than other architectures.

## Dependencies
It includes `<stdint.h>` and, for Android page size detection, `<unistd.h>`.

## Integration points
Every listed Scudo file indirectly uses these macros for conditional compilation, allocator layout, memory tagging availability, pointer formatting, and lock/mapping backend selection.

## Risks
Incorrect platform detection can compile the wrong backend or select invalid allocator assumptions. Alignment and mmap-range constants affect ABI-visible allocator behavior and memory layout.

## Test/build signals
Cross-compilation across Linux, Android, Fuchsia, Trusty, 32-bit, 64-bit, AArch64, and non-AArch64 targets is the main validation signal.
