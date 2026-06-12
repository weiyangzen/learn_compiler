# Research: sources/llvm-project/libcxx/include/__new/interference_size.h

## Purpose

Defines C++17 hardware interference size constants used to avoid false sharing or encourage constructive sharing.

## Important APIs/data structures

Provides inline constexpr `hardware_destructive_interference_size` and `hardware_constructive_interference_size`, mapped to compiler-provided `__GCC_DESTRUCTIVE_SIZE` and `__GCC_CONSTRUCTIVE_SIZE`.

## Control flow

No runtime behavior exists; constants are available only in C++17 and later.

## Dependencies

Depends on size type, libc++ configuration, and compiler definitions for constructive/destructive interference sizes.

## Integration points

Exposed through `<new>` for cache-line-aware layout code and tests that query standard interference constants.

## Risks

Values are implementation and target sensitive. Incorrect compiler macro wiring can make the constants unavailable or misleading for layout padding decisions.

## Test/build signals

Build signals include C++17 availability tests and target configuration checks that compiler macros are defined.
