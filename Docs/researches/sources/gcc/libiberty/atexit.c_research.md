# Research: sources/gcc/libiberty/atexit.c

## Purpose
This file implements `atexit` in terms of `on_exit` on systems that lack a native ANSI C `atexit`. It is a minimal compatibility bridge for process-exit callback registration.

## Important APIs/data structures
- `atexit(void (*f)(void))` is the only exported function.
- The implementation is only compiled when `HAVE_ON_EXIT` is defined.

## Control flow
If the host advertises `on_exit`, `atexit` simply calls `on_exit(f, 0)` and returns `0`. There is no local bookkeeping, no error propagation, and no fallback path in this file when `HAVE_ON_EXIT` is absent.

## Dependencies
- Depends on `config.h` for `HAVE_ON_EXIT`.
- Relies on the host C library to provide `on_exit`.

## Integration points
- `Makefile.in` treats `atexit.o` as a `CONFIGURED_OFILES` member, so configure decides whether this wrapper should supplement the platform.
- Any `libiberty` facility that registers shutdown hooks can rely on this symbol on hosts without native `atexit`.

## Risks
- `on_exit` does not perfectly match `atexit` semantics on every platform, so this wrapper assumes sufficient compatibility.
- The return value is always `0`; failures from `on_exit` are ignored.
- If `HAVE_ON_EXIT` is false, this file contributes no symbol at all.

## Test/build signals
- `Makefile.in` has a dedicated object rule and includes `atexit.o` in `testlib.a`.
- The extremely small scope and compile-time guard indicate this file is purely a platform shim, validated primarily through configure and link success.
