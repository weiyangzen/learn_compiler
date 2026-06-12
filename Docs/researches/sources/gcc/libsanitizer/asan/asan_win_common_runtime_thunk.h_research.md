# Research: sources/gcc/libsanitizer/asan/asan_win_common_runtime_thunk.h

## Purpose
`asan_win_common_runtime_thunk.h` declares the CRT section layout and shared hook prototypes required by Windows ASan thunk implementations.

## Important APIs/data structures
- Compile-time guard: active only for `SANITIZER_STATIC_RUNTIME_THUNK` or `SANITIZER_DYNAMIC_RUNTIME_THUNK`.
- Included dependency: `sanitizer_common/sanitizer_win_defs.h`.
- Section declarations:
  - `.CRT$XIB`
  - `.CRT$XID`
  - `.CRT$XCAB`
  - `.CRT$XTW`
  - `.CRT$XTY`
  - `.CRT$XLAB`
- Prototype: `extern "C" void __asan_initialize_static_thunk();` when static thunking is enabled.

## Control flow
This header does not execute logic itself. Instead, it defines the linker section names used by the thunk source files to place initialization callbacks before or after specific CRT phases. Those section contracts are what make the Windows thunk startup and teardown ordering deterministic.

## Dependencies
- Windows-specific sanitizer definitions from `sanitizer_win_defs.h`.

## Integration points
- Included by `asan_win_common_runtime_thunk.cpp`, `asan_win_dynamic_runtime_thunk.cpp`, and `asan_win_static_runtime_thunk.cpp`.
- The `.CRT$XTW`/`.CRT$XTY` section declarations are used by the dynamic thunk to bracket global destructor callbacks.
- The static thunk prototype connects the common init path to the static-interception implementation.

## Risks
- This file encodes linker/CRT conventions in preprocessor form; section name changes or linker incompatibilities can break startup semantics without ordinary compile errors.
- Because the header is shared across thunk modes, accidental edits affect multiple Windows linkage strategies simultaneously.

## Test/build signals
- Correct placement of initialization symbols into the declared sections is the practical validation signal.
- Windows builds that depend on early thunk initialization or global-unregistration scheduling indirectly validate this header.
