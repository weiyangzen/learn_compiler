# Research: sources/linux/arch/s390/include/asm/march.h

## Purpose
Publishes compile-time architecture-generation feature macros for different IBM z machine levels.

## Important APIs/data structures
Defines `MARCH_HAS_Z10_FEATURES` unconditionally and conditionally defines `MARCH_HAS_Z196_FEATURES`, `MARCH_HAS_ZEC12_FEATURES`, `MARCH_HAS_Z13_FEATURES`, `MARCH_HAS_Z14_FEATURES`, `MARCH_HAS_Z15_FEATURES`, `MARCH_HAS_Z16_FEATURES`, and `MARCH_HAS_Z17_FEATURES`.

## Control flow
There is no runtime logic. Other headers branch on these macros to pick instruction sequences or optimized implementations at compile time.

## Dependencies
Depends on Kconfig symbols like `CONFIG_HAVE_MARCH_Z196_FEATURES` and excludes most feature declarations in the decompressor build.

## Integration points
Consumed by low-level performance-sensitive code such as `asm/percpu.h`, where instruction availability changes which atomic/percpu primitives can be emitted.

## Risks
These macros expose the configured minimum toolchain/CPU model assumptions. If they drift from actual build configuration or allowed runtime targets, compiled code may use instructions unsupported by deployed machines.

## Test/build signals
Signals come from successful compilation of feature-specific code paths and boot on the intended minimum machine generation.
