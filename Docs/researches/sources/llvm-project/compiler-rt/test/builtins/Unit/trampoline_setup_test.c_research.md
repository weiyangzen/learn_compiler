# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/trampoline_setup_test.c

## Purpose
This file tests compiler-rt support involved in executable stack/trampoline setup for nested functions. The comments note that PowerPC compilers may call `__trampoline_setup`, while i386 and x86_64 may call `___enable_execute_stack`.

## Important APIs/Data Structures
The file does not explicitly declare a compiler-rt function; instead, it relies on compiler-generated calls when nested functions are used. It defines `typedef int (*nested_func_t)(int x)` and a global `proc` function pointer. The nested function `bar` captures local variables `c` and `d`, forcing the compiler to build a callable trampoline.

## Control Flow
Because nested functions are a GNU C extension not supported by Clang, the real test body is compiled only when `!defined(__clang__)`. In that path, `main` defines locals, defines nested `bar`, assigns it to global `proc`, mutates captured locals, and verifies that calls through the trampoline observe updated frame values. Under Clang, `main` prints `skipped`.

## Dependencies
The source includes `<stdio.h>`, `<string.h>`, and `<stdint.h>`, though the active logic only needs standard I/O for the skip path. The runtime dependency is implicit: generated trampoline setup support must be supplied by `%librt` when the compiler emits it.

## Integration Points
Lit runs the test with `%clang_builtins` and `%librt`, gated by `librt_has_trampoline_setup`. Its useful execution depends on using a compiler mode that supports nested functions; under Clang the source intentionally does not exercise the builtin.

## Risks
The test mostly skips in Clang-based configurations, so it may be more useful for GCC-compatible compiler-rt testing than standard LLVM Clang runs. Nested-function trampolines are target- and ABI-sensitive, and executable stack policy can vary by platform.

## Test/Build Signals
On a compiler supporting nested functions, expected results are `(*proc)(3) == 43` after changing `c`, and `(*proc)(4) == 40` after changing `d`. Any mismatch exits `1`. Clang builds print `skipped` and return `0`.
