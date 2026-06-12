# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_interceptors.cpp

## Purpose
This file implements HWASan standard-library and pthread interceptors for non-Fuchsia platforms. It checks memory ranges around common libc/syscall operations, protects HWASan shadow layout from mmap/munmap misuse, manages thread entry/exit wrapping, and intercepts setjmp/longjmp-related control flow.

## Important APIs/Data Structures
Important macros include `HWASAN_READ_RANGE`, `HWASAN_WRITE_RANGE`, `COMMON_INTERCEPTOR_*`, `COMMON_SYSCALL_*`, and `HWASAN_INTERCEPT_FUNC`. `HWAsanInterceptorContext` names active interceptors. `ThreadStartArg` stores the signal mask captured before `pthread_create`. Key functions are `mmap_interceptor`, `munmap_interceptor`, `HwasanThreadStartFunc`, pthread interceptors, `__sigjmp_save`, `InternalLongjmp`, longjmp interceptors, `OnExit`, and `InitializeInterceptors`.

## Control Flow
When interceptors are enabled, sanitizer common interceptor includes expand using HWASan memory-range checks. `pthread_create` blocks signals, stores callback arguments through `hwasanThreadArgRetval`, and starts a wrapper that calls `__hwasan_thread_enter` before invoking the user callback. Longjmp interceptors validate HWASan jmp-buffer magic, clear stack tags up to the target stack pointer, optionally restore signal masks, and restore saved registers in inline assembly.

## Dependencies
The file depends on HWASan checks, allocator, mapping, platform interceptor selection, thread/thread-list helpers, interception infrastructure, sanitizer errno/Linux support, and stack depot. It also includes sanitizer common interceptor and syscall implementation fragments.

## Integration Points
`hwasan.cpp` calls `InitializeInterceptors` during runtime startup. The file bridges libc/pthread calls to HWASan thread state and shadow/tag checking, and coordinates with architecture setjmp assembly files through `__sigjmp_save` and the `__hw_jmp_buf` layout in `hwasan.h`.

## Risks
Interceptor initialization is platform-sensitive and disabled on Fuchsia. mmap/munmap wrappers must not allow application mappings over shadow memory. Longjmp register layouts must match assembly wrappers and architecture ABIs. Thread wrappers must preserve signal masks and avoid leaking argument storage on failed creation.

## Test/Build Signals
Signals include successful `check-hwasan` interceptor tests, pthread lifecycle tests, mmap/munmap layout tests, longjmp/setjmp tests, and builds with `HWASAN_WITH_INTERCEPTORS` across Linux architectures.
