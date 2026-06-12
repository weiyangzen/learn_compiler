# Research: sources/gcc/libsanitizer/asan/asan_rtl_static.cpp

## Purpose
`asan_rtl_static.cpp` is a Windows-oriented stub translation unit for the static ASan runtime library. It exists primarily to satisfy static-library build requirements and to provide assembly-callable wrappers for weakly defined report functions.

## Important APIs/data structures
- `REPORT_FUNCTION(Name)` macro declares a weak imported report function and defines a companion `Name##_asm(uptr addr)` wrapper.
- Wrapper exports include `__asan_report_load{1,2,4,8,16}_asm` and `__asan_report_store{1,2,4,8,16}_asm`.
- No persistent data structures are defined; the file is intentionally minimal.

## Control flow
There is no runtime initialization here. Each generated `_asm` wrapper simply forwards its address argument to the corresponding weak ASan report function. This allows assembly helpers such as the x86_64 fast-path check routines to jump to stable wrapper names even when the underlying report symbols are weakly linked.

## Dependencies
- `sanitizer_common/sanitizer_common.h` for `SANITIZER_WEAK_ATTRIBUTE` and `uptr`.
- The actual report implementations are expected from the main ASan runtime (`asan_rtl.cpp` or equivalent platform runtime).

## Integration points
- `asan_rtl_x86_64.S` jumps to these `_asm` wrappers on check failure.
- Windows static-library builds use this file to avoid an empty archive member set for `asan_static`.
- Because the declarations are weak, other runtime objects provide the real reporting behavior.

## Risks
- The wrappers cover only fixed-size report functions defined in this file; if assembly code starts depending on additional report symbol shapes, this file must be updated in lockstep.
- Weak linkage means unresolved or unexpectedly overridden symbols can fail late at link time or at runtime depending on platform/toolchain behavior.

## Test/build signals
- The comment explicitly ties the file to a Windows static-library build workaround, so successful creation of `asan_static` is the primary build signal.
- If assembly-generated fast-path checks link successfully against `_asm` symbols, the wrapper set is complete enough for the targeted build.
