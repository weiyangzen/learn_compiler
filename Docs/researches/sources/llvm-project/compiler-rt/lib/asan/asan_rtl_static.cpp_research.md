# Research: sources/llvm-project/compiler-rt/lib/asan/asan_rtl_static.cpp

## Purpose
`asan_rtl_static.cpp` provides a small static-runtime companion, primarily for build compatibility and assembly thunk integration. It defines `_asm` wrappers that forward assembly fast-path failures to weak ASan report functions.

## Important APIs/Data Structures
- `REPORT_FUNCTION(Name)` declares a weak `Name(uptr addr)` report function and defines `Name##_asm(uptr addr)` forwarding to it.
- Wrappers are generated for load/store report functions with sizes 1, 2, 4, 8, and 16.

## Control Flow
Assembly callbacks from `asan_rtl_x86_64.S` jump to `__asan_report_load*_asm` or `__asan_report_store*_asm`. These wrappers call the normal weak C report function, allowing static-library layouts to satisfy assembly references.

## Dependencies
The file depends on `sanitizer_common.h` for `SANITIZER_WEAK_ATTRIBUTE` and ASan's `uptr` type in namespace context.

## Integration Points
- `asan_rtl_x86_64.S` uses the `_asm` symbols as failure targets.
- Static ASan library builds include this file so the archive is nonempty and assembly references resolve.
- The real report implementations are supplied by `asan_rtl.cpp`.

## Risks
- Wrapper names must exactly match assembly jump targets.
- Weak references assume the real runtime report functions are linked when instrumentation can fail.

## Test/Build Signals
- Static runtime builds should link without missing `_asm` symbols.
- x86_64 assembly fast-path tests should confirm failed checks reach normal ASan diagnostics.
- Windows/static archive builds should continue to accept this file as the minimal static-library content.
