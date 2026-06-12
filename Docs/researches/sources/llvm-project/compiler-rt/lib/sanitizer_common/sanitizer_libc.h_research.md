# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_libc.h

## Purpose
`sanitizer_libc.h` declares the sanitizer internal libc subset. It gives runtime code stable `internal_*` functions that are safe to call when real libc functions may be intercepted.

## Important APIs/Data Structures
The header declares memory, string, wide-string, conversion, file descriptor constants, `internal_ftruncate`, process/time/thread helpers, `internal_dlinfo`, and `internal_iserror`. It defines `kInvalidFd`, `kStdinFd`, `kStdoutFd`, and `kStderrFd`, and inline aliases for the exported sanitizer memory builtins.

## Control Flow
The header contains only inline forwarding for `internal_memcpy`, `internal_memmove`, and `internal_memset`. Other behavior is provided by `sanitizer_libc.cpp` or platform-specific files.

## Dependencies
It includes only `sanitizer_internal_defs.h` by design and warns not to include other sanitizer runtime headers. That keeps it usable in low-level and interceptor-sensitive contexts.

## Integration Points
Common runtime files include this header for string and memory primitives. Platform files such as Haiku provide OS-specific declarations from this API, while common source files implement portable string/memory portions.

## Risks
Missing platform implementations surface as link errors. Callers may assume full libc semantics where only sanitizer-specific semantics are guaranteed. The descriptor constants are macros so they can be used in linker-initialized globals.

## Test/Build Signals
Compiler-rt builds validate that every referenced `internal_*` function is implemented for a platform. Runtime tests should exercise memory/string helpers and platform wrappers through common sanitizer code paths.
