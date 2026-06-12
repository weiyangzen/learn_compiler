# Research: sources/llvm-project/libc/src/pthread/pthread_key_create.cpp

## Purpose
This source implements `pthread_key_create` for LLVM libc thread-specific storage, translating POSIX-facing calls into internal thread support primitives and errno-style results.

## Important APIs/Data Structures
- Primary symbols: `pthread_key_create`.
- Key data structures are public pthread types for thread-specific storage and the matching LLVM libc support-thread object where this file contains implementation code.
- Direct includes: `pthread_key_create.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/threads/thread.h`, `pthread.h`.

## Control Flow
- The function initializes default attributes when needed, reads stack/guard/detach settings, validates POSIX constraints, calls `Thread::run`, and maps unexpected creation failures to `EAGAIN`.

## Dependencies
- LLVM libc pthread support depends on public pthread type headers, `src/__support/common.h`, config macros, and internal support-thread primitives selected by the concrete API.
- Direct include surface: `pthread_key_create.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/__support/threads/thread.h`, `pthread.h`.

## Integration Points
- Integrated as part of the LLVM libc pthread subsystem; public callers reach `pthread_key_create` through libc ABI headers while this source connects to internal support code.

## Risks
- POSIX synchronization behavior is sensitive to object lifetime, null or invalid inputs, process-shared semantics, robust-mutex gaps, and exact errno mapping.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for pthread_key_create.
- Tests should cover normal operation plus invalid arguments, timeout/busy/deadlock cases, object lifetime, and concurrent wait/wake or lock/unlock interleavings relevant to the file.
