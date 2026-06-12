# Research: sources/llvm-project/libc/src/pthread/pthread_create.cpp

## Purpose
This source implements `pthread_create` for LLVM libc thread creation, translating POSIX-facing calls into internal thread support primitives and errno-style results.

## Important APIs/Data Structures
- Primary symbols: `pthread_create`.
- Key data structures are public pthread types for thread creation and the matching LLVM libc support-thread object where this file contains implementation code.
- Direct includes: `pthread_create.h`, `pthread_attr_destroy.h`, `pthread_attr_init.h`, `pthread_attr_getdetachstate.h`, `pthread_attr_getguardsize.h`, `pthread_attr_getstack.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/macros/optimization.h`, `src/__support/threads/thread.h`, `pthread.h`.

## Control Flow
- The function initializes default attributes when needed, reads stack/guard/detach settings, validates POSIX constraints, calls `Thread::run`, and maps unexpected creation failures to `EAGAIN`.

## Dependencies
- LLVM libc pthread support depends on public pthread type headers, `src/__support/common.h`, config macros, and internal support-thread primitives selected by the concrete API.
- Direct include surface: `pthread_create.h`, `pthread_attr_destroy.h`, `pthread_attr_init.h`, `pthread_attr_getdetachstate.h`, `pthread_attr_getguardsize.h`, `pthread_attr_getstack.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/macros/optimization.h`, ... .

## Integration Points
- Integrated as part of the LLVM libc pthread subsystem; public callers reach `pthread_create` through libc ABI headers while this source connects to internal support code.

## Risks
- POSIX synchronization behavior is sensitive to object lifetime, null or invalid inputs, process-shared semantics, robust-mutex gaps, and exact errno mapping.
- Public pthread object storage must remain size/alignment-compatible with the internal support-thread object it represents.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for pthread_create.
- Tests should cover normal operation plus invalid arguments, timeout/busy/deadlock cases, object lifetime, and concurrent wait/wake or lock/unlock interleavings relevant to the file.
