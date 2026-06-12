# Research: sources/llvm-project/compiler-rt/lib/safestack/safestack_platform.h

## Purpose
Provides SafeStack's minimal platform abstraction for thread ids, targeted signal probing, and mmap/mprotect/munmap without depending on sanitizer_common runtime code.

## Important APIs/Data Structures
Defines platform support checks, `SANITIZER_LINUX_USES_64BIT_SYSCALLS`, NetBSD/Solaris real-libc lookup macros, `ThreadId`, `GetTid`, `TgKill`, `Mmap`, `Munmap`, and `Mprotect`.

## Control Flow
Inline functions choose implementations through compile-time platform macros. Linux uses syscalls directly, FreeBSD uses `thr_self`/`SYS_thr_kill2`/syscall variants, NetBSD resolves real libc symbols where needed, and Solaris uses thread/libc underscored entry points. 32-bit Linux mmap uses `mmap2` and validates page-aligned offsets.

## Dependencies
Depends on `safestack_util.h`, sanitizer platform macros, system headers for `dlfcn`, errno, mmap, syscall, thread ids, and OS-specific thread APIs.

## Integration Points
`safestack.cpp` uses these wrappers to allocate guard-protected unsafe stacks and detect when exiting thread stacks can be unmapped.

## Risks
Platform syscall ABI details are fragile, especially mmap argument forms and x32/32-bit offset handling. The header hard-errors unsupported platforms. NetBSD dynamic lookup aborts if real symbols cannot be found.

## Test/Build Signals
Cross-platform SafeStack builds are the main signal. Runtime tests should create/destroy threads on Linux, FreeBSD, NetBSD, and Solaris targets where supported.

