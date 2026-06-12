# Research: sources/gcc/libsanitizer/hwasan/hwasan_interceptors.cpp

## Purpose
This file implements libc/pthread/setjmp-longjmp interception for non-Fuchsia HWASan builds. It reuses large parts of `sanitizer_common` interception infrastructure while selectively re-enabling only the pieces HWASan wants.

## Important APIs/Data Structures
Important pieces include `HWAsanInterceptorContext`, the `mmap_interceptor` and `munmap_interceptor` templates, pthread interceptors, longjmp helpers, `OnExit`, and `InitializeInterceptors`. The file also defines `__sigjmp_save`, `InternalLongjmp`, and wrappers for `longjmp`, `siglongjmp`, and `__libc_longjmp` based on the custom `__hw_jmp_buf` ABI from `hwasan.h`.

## Control Flow
First, the file configures sanitizer_common macros so reads/writes are checked through `CheckAddressSized`. It then overrides `mmap`/`munmap` to prevent user mappings from overlapping HWASan shadow space and to zero-tag new mappings. Pthread interceptors wrap thread creation and teardown so `__hwasan_thread_enter/exit` execute around user callbacks and thread return-value bookkeeping stays synchronized. The longjmp path validates HWASan-managed jump buffers, clears tags on the abandoned stack via `__hwasan_handle_longjmp`, restores registers manually, and resumes execution. `InitializeInterceptors()` finally installs the common interceptors plus HWASan-specific pthread/vfork/longjmp hooks.

## Dependencies
It depends on `hwasan_platform_interceptors.h`, allocator and thread support, `interception/interception.h`, `sanitizer_common` interceptor/syscall include fragments, and platform signal/jump-buffer assumptions.

## Integration Points
This file is the main integration layer between `libhwasan` and libc/libpthread. It relies on `hwasan_platform_interceptors.h` to disable most default sanitizer_common wrappers, on `hwasan_linux.cpp` for `__hwasan_thread_enter/exit`, and on assembly support in `hwasan_interceptors_vfork.S`.

## Risks
This is one of the most ABI-sensitive files in the runtime. Symbol interposition, pthread semantics, jump-buffer layouts, and architecture-specific register restore sequences all have to match the host libc and compiler ABI. Mistakes can yield silent corruption instead of clean sanitizer reports.

## Test/Build Signals
Signals include the `HWASAN_WITH_INTERCEPTORS` build gate, explicit interception of `pthread_*`, `vfork`, and `longjmp` symbols, and the fallback warnings for unexpected `jmp_buf` contents. End-to-end thread and longjmp sanitizer tests are the real validation path.
