# Research: sources/gcc/libitm/config/linux/x86/futex_bits.h

## Purpose
Implements raw x86 and x86_64 Linux futex syscalls for libitm without going through libc `syscall()`. It provides the lowest-level wait/wake primitive used by the Linux lock implementation on x86.

## Important APIs/Data Structures
Defines `SYS_futex` per ABI and `sys_futex0(std::atomic<int> *addr, int op, int val)` in two variants: `syscall` on x86_64 using `%r10` for the fourth argument slot, and `int $0x80` on 32-bit x86. There are no additional data structures.

## Control Flow
The wrapper simply marshals arguments into the ABI-defined registers, performs the system call, and returns the raw kernel result. Error handling is left to the caller in `futex.cc`, which interprets negative returns.

## Dependencies
Depends on x86 Linux syscall conventions and on callers from `config/linux/futex.cc`. It is selected specifically for x86 instead of the generic libc-based `futex_bits.h`.

## Integration Points
This file is the x86-specific backend for futex-based waiting in libitm, and therefore part of the synchronization substrate beneath `gtm_rwlock`.

## Risks
Any change in syscall argument conventions or clobber assumptions would immediately break contention behavior. The file also has split 32-bit and 64-bit logic, so one ABI can regress while the other still appears healthy.

## Test/Build Signals
Build success on both x86 and x86_64 toolchains is useful. Multi-threaded contention tests through transactional serial-lock paths are the real runtime signal.
