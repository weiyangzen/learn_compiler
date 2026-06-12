# Research: sources/llvm-project/compiler-rt/lib/interception/interception_aix.cpp

## Purpose

`interception_aix.cpp` implements AIX-specific real-function lookup for sanitizer interceptors. It compensates for AIX `dlsym` limitations by falling back to internal libc symbols or sanitizer string/memory implementations for selected functions.

## Important APIs and Data Structures

The key API is `__interception::InterceptFunction(const char *name, uptr *ptr_to_real, uptr func, uptr wrapper)`. Internal helpers include `GetFuncAddr`, wrapper functions for `___strcpy`, `___memcpy`, and `___memmove`, and architecture-dependent symbol-name macros such as `___memcpy64`.

## Control Flow

`InterceptFunction` calls `GetFuncAddr`, stores the result in `ptr_to_real`, and reports success only when a real address exists and the symbol being patched is the sanitizer wrapper. `GetFuncAddr` tries `dlsym(RTLD_NEXT, name)`, falls back for common string/memory functions, and rejects self-resolution to the wrapper.

## Dependencies

The file depends on `interception.h`, sanitizer common string/memory helpers, AIX `dlfcn.h`, `stddef.h`, word-size macros, and AIX libc internal symbol names.

## Integration Points

`interception_aix.h` exposes the macro that routes `INTERCEPT_FUNCTION` here on AIX. Sanitizer interceptors use the stored real-function pointer to delegate to libc behavior.

## Risks

Fallback mappings are narrow and must match AIX libc symbol availability. Returning sanitizer internal routines for some string functions may differ subtly from libc edge cases. Self-resolution detection prevents recursive wrappers.

## Test/Build Signals

Signals include successful AIX-only compilation, non-null real pointers for supported functions, no recursion into wrappers, and correct sanitizer interceptor operation for string and memory functions that AIX does not export normally.
