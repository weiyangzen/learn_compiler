# Research: sources/gcc/libsanitizer/interception/interception_linux.cpp

## Purpose
This file implements the Linux/FreeBSD/NetBSD/Solaris/Haiku runtime half of symbol interception. It resolves original function addresses and stores them into the `REAL(...)` slots declared by `interception.h`.

## Important APIs/data structures
- `GetFuncAddr(const char *name, uptr trampoline)` resolves the next real symbol with `dlsym(RTLD_NEXT, ...)`, then falls back to `RTLD_DEFAULT` if necessary.
- `InterceptFunction(const char *name, uptr *ptr_to_real, uptr func, uptr trampoline)` stores the resolved address and returns success only when the public symbol still points at the trampoline.
- GNU-versioned resolution is handled by `GetFuncAddr(const char *name, const char *ver)` and the overload of `InterceptFunction` that uses `dlvsym`.
- NetBSD adds a local `StrCmp` helper and a rename workaround for `sigaction` to `__sigaction14`.

## Control flow
At initialization time, an interceptor calls into `InterceptFunction(...)`. The implementation resolves the target symbol, writes the result into the caller-provided real-function slot, and checks that the visible symbol still matches the expected trampoline. If `RTLD_NEXT` cannot see the real function because of load order, the code falls back to `RTLD_DEFAULT` but rejects self-resolution to the wrapper.

## Dependencies
It depends on `interception.h`, `<dlfcn.h>`, platform macros from sanitizer common headers, and the trampoline/wrapper conventions established in `interception.h`.

## Integration points
This source is the runtime backend used by `INTERCEPT_FUNCTION_LINUX_OR_FREEBSD` from `interception_linux.h`. It is therefore the direct bridge from sanitizer runtime initialization code to `dlsym`/`dlvsym`.

## Risks
Dynamic-loader ordering is a core risk. The fallback comment explicitly notes cases where the sanitizer DSO appears later than the target DSO, which prevents true interception even if the real address can still be found. Platform-specific renames like NetBSD `sigaction` are another maintenance hotspot.

## Test/build signals
The implementation is small and single-purpose, which is a positive sign for auditability. Build-wise, it is compiled into `libinterception.la`; behavior-wise, success is observable through whether `INTERCEPT_FUNCTION(...)` returns true and populates a non-null real-function pointer.
