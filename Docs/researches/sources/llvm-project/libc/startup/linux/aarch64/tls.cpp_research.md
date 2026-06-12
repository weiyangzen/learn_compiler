# Research: sources/llvm-project/libc/startup/linux/aarch64/tls.cpp

## Purpose
Provides startup runtime implementation for `sources/llvm-project/libc/startup/linux/aarch64/tls.cpp`, participating in process or image entry before user `main` runs.

## Important APIs/Data Structures
Primary callable(s): `bool set_thread_ptr(uintptr_t val)`, `void init_tls(TLSDescriptor &tls_descriptor)`, `void cleanup_tls(uintptr_t addr, uintptr_t size)`.

## Control Flow
Initializes a TLS block from the PT_TLS metadata recorded in `app`, allocates memory when needed, copies the initial image, computes the target-specific thread pointer, exposes cleanup, and installs the thread pointer through the architecture syscall or register mechanism.

## Dependencies
Includes: `hdr/sys_mman_macros.h`, `src/__support/OSUtil/linux/syscall_wrappers/mmap.h`, `src/__support/OSUtil/syscall.h`, `src/__support/macros/config.h`, `src/__support/threads/thread.h`, `src/string/memory_utils/inline_memcpy.h`, `startup/linux/do_start.h`, `arm_acle.h`, `sys/syscall.h`.

## Integration Points
Called by `do_start.cpp` through declarations in `do_start.h`; selected by the architecture CMake startup target.

## Risks
TLS alignment, thread-pointer offsets, canary placement, mmap failure handling, and pre-errno syscall use are critical platform-specific risks.

## Test/Build Signals
Signals include startup tests using thread-local variables, stack protector paths where enabled, and clean process exit without TLS mapping leaks.
