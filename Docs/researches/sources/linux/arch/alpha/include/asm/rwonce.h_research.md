# Research: sources/linux/arch/alpha/include/asm/rwonce.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `rwonce.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_RWONCE_H, __READ_ONCE`.

## Control Flow
- Macro definitions such as `__ASM_RWONCE_H, __READ_ONCE` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm/barrier.h`.
- Includes `asm-generic/rwonce.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `__ASM_RWONCE_H, __READ_ONCE`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
