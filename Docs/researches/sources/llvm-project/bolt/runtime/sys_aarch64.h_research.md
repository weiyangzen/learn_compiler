# Research: sources/llvm-project/bolt/runtime/sys_aarch64.h

## Purpose

`sys_aarch64.h` supplies AArch64-specific machine-state save/restore macros and direct Linux syscall wrappers for BOLT's freestanding runtime. It lets `instr.cpp` and `hugify.cpp` run without libc while preserving application register state around injected runtime hooks.

## Important APIs and Data Structures

- `SAVE_ALL` stores general-purpose registers `x0` through `x30` plus `nzcv` flags while maintaining 16-byte stack alignment.
- `RESTORE_ALL` restores the saved registers and flags in the reverse order.
- `getTextBaseAddress()` computes the runtime-to-static text address delta using `__hot_end`.
- Syscall wrappers include `__read`, `__write`, `__mmap`, `__munmap`, `__exit`, `__open`, `__getdents64`, `__readlink`, `__lseek`, `__ftruncate`, `__close`, `__madvise`, `__uname`, `__nanosleep`, `__fork`, `__mprotect`, `__getpid`, `__getppid`, `__setpgid`, `__getpgid`, `__kill`, `__fsync`, `__sigprocmask`, and `__prctl`.

## Control Flow

Runtime entry hooks emit `SAVE_ALL`, call C++ helper code, then emit `RESTORE_ALL` before returning or branching to a trampoline. Syscall wrappers bind arguments to the Linux AArch64 syscall ABI registers (`x0`-`x5` and syscall number in `w8`), execute `svc #0`, move the result out of `x0`, and declare condition-code and memory clobbers. `__fork()` is implemented with `clone` using flags equivalent to a fork-like child process for this runtime's needs.

## Dependencies

The header depends on Linux AArch64 syscall numbers and calling conventions, the `dirent64`, `UtsNameTy`, and `timespec` types declared by `common.h`, and the BOLT-emitted `__hot_end` symbol for text-base computation. It is included only from within the anonymous namespace opened by `common.h`.

## Integration Points

`common.h` includes this header when compiling for `__aarch64__` or `__arm64__`. `instr.cpp` uses its save/restore macros for entry, fini, and indirect-call handlers and uses the syscall wrappers for profile dumping and process management. `hugify.cpp` uses the same save/restore macros and mmap/madvise/mprotect/prctl wrappers for hot-text huge-page handling.

## Risks

Every wrapper is ABI-sensitive: wrong syscall numbers, register constraints, clobbers, or return-width moves can produce silent runtime corruption. `SAVE_ALL`/`RESTORE_ALL` must stay synchronized with stack offsets used by instrumentation handlers in `instr.cpp`. `getTextBaseAddress()` assumes the embedded static address of `__hot_end` and the dynamic address calculation remain valid under BOLT's rewritten layout. Signal-mask size is hard-coded by callers, so wrapper semantics must match Linux expectations.

## Test and Build Signals

Build signals include successful aarch64 runtime archive compilation with general-register-only and no-outline-atomics flags when supported. Runtime signals include correct startup/fini trampoline return, preserved registers and flags after instrumentation hooks, successful profile file syscalls, correct parent-watcher behavior, valid `getTextBaseAddress()` adjustment for indirect-call target lookup, and successful hugify syscalls on AArch64 Linux.
