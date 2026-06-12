# Research: sources/gcc/libitm/config/linux/futex_bits.h

## Purpose
Provides the generic Linux futex syscall wrapper for architectures that can safely route through libc `syscall()`. It is the fallback target-independent implementation of `sys_futex0`.

## Important APIs/Data Structures
Defines `static inline long sys_futex0(std::atomic<int> *addr, int op, int val)`. It uses `SYS_futex`, `syscall`, and `errno` to translate libc’s `-1`/`errno` convention into libitm’s direct negative-errno return style.

## Control Flow
The wrapper performs one `syscall(SYS_futex, ...)` with a null timeout/extra argument, then returns either the raw nonnegative result or `-errno` if libc reported failure. There is no retry or feature fallback in this layer; that logic lives in `futex.cc`.

## Dependencies
Depends on `<unistd.h>`, `<sys/syscall.h>`, and `<errno.h>`. It is selected by `config/linux/futex.cc` when no architecture-specific `futex_bits.h` overrides it.

## Integration Points
This file is the generic bottom layer for futex-based waiting in libitm on Linux. Higher-level wait/wake and lock code use it uniformly through the `sys_futex0` name.

## Risks
The comment explicitly calls out ARM as an exception where this approach is not universally safe, which is why some targets override it. As a generic wrapper, its main risk is being used on an architecture whose syscall ABI needs custom register handling.

## Test/Build Signals
Successful compilation on mainstream Linux targets is expected. Contention tests through `futex_wait` and `futex_wake` validate that libc syscall routing behaves as expected for the selected architecture.
