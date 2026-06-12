# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_internal_defs.h

## Purpose
`sanitizer_internal_defs.h` defines foundational sanitizer runtime types, attributes, visibility macros, checks, integer limits, and namespace aliases. It is the portability base for common runtime code.

## Important APIs/Data Structures
The file defines sanitizer integer aliases (`uptr`, `sptr`, `u8` through `u64`, signed variants, `fd_t`, `error_t`, `pid_t`, `OFF_T`, `ThreadID`, `Tid`, `StackID`), attributes (`ALWAYS_INLINE`, `NOINLINE`, `NORETURN`, `THREADLOCAL`, `FORMAT`, `WARN_UNUSED_RESULT`), visibility/weak macros, check macros, `LinkerInitialized`, caller/frame helpers, `HANDLE_EINTR`, and integral limits.

## Control Flow
Most behavior is compile-time conditional selection by compiler, platform, word size, and sanitizer mode. Runtime control appears in macros like `CHECK`, `RAW_CHECK`, `UNREACHABLE`, `Trap`, and `HANDLE_EINTR`, which route failures to `CheckFailed`, `RawWrite`, `Die`, or retry interrupted calls.

## Dependencies
It includes `sanitizer_platform.h` and `sanitizer_redefine_builtins.h`. It deliberately avoids standard integer/system headers and reconstructs necessary types from compiler builtins and platform macros.

## Integration Points
Nearly every sanitizer common file depends on this header. It also imports the `__sanitizer` namespace into tool namespaces such as `__asan`, `__tsan`, `__ubsan`, `__scudo`, and others.

## Risks
Type definitions must match platform ABIs exactly. Visibility and weak-hook macros must match linker support. Check macros evaluate values through `u64`, which is appropriate for diagnostics but can obscure signedness. Broad namespace aliasing makes changes high-impact.

## Test/Build Signals
The strongest signals are full cross-platform compiler-rt builds. Unit tests should exercise check-failure formatting, weak hooks, thread-local declarations, `HANDLE_EINTR`, caller/frame helpers, and ABI-size assumptions for `fd_t`, `OFF_T`, and pointer aliases.
