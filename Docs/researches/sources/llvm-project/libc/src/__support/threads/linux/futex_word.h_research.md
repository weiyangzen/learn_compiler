# Research: sources/llvm-project/libc/src/__support/threads/linux/futex_word.h

## Purpose
Defines the Linux futex word type and selects the correct futex syscall number.

## Important APIs/Data Structures
`FutexWordType` is `uint32_t`. `FUTEX_SYSCALL_ID` selects `SYS_futex` when available or `SYS_futex_time64` otherwise.

## Control Flow
Preprocessor checks choose the syscall ID at compile time.

## Dependencies
Depends on stdint proxy, config macros, and `<sys/syscall.h>`.

## Integration Points
Included by Linux futex utilities and transitively by all Linux futex-backed synchronization code.

## Risks
The fallback to `SYS_futex_time64` assumes availability when `SYS_futex` is absent. Futex ABI requires a 32-bit aligned word, so changing the type would break syscall compatibility.

## Test/Build Signals
Builds on 32-bit and 64-bit Linux targets should verify the selected syscall exists. Runtime futex tests indirectly validate the word type.
