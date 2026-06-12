# Research: sources/llvm-project/compiler-rt/test/nsan/new_delete_test.cpp

## Purpose
This file is a NumericalStabilitySanitizer allocator ABI coverage. It exercises scalar, array, aligned, nothrow, and sized delete forms so NSan interposition does not break C++ allocation APIs. Source comments note: From sanitizer_common/TestCases/Linux/new_delete_test.cpp

## Important APIs/data structures
includes `<cstddef>`; defines or references key symbols `new`, `delete`, `main`.
High-signal call sites or macros include `break_optimization`, `delete`, `throw`, `std::align_val_t`, `new`, `alignas`, `__volatile__`, `main`.

## Control flow
Runtime control starts in `main`, throws/catches exceptions.

## Dependencies
Depends on `%clangxx_nsan`, `%clangxx`, `%clang`, `not`, `%run`, `<cstddef>`.

## Integration points
Integrates with the NSan lit substitutions (`%clangxx_nsan`, `%run`) and sanitizer runtime diagnostics, usually asserting warning text with FileCheck or a clean process exit for stable algorithms.

## Risks
the main risk is silent drift between this minimal fixture and the runtime behavior it is meant to pin down.

## Test/build signals
2 RUN command(s). Representative RUN command: `%clangxx_nsan -fno-sized-deallocation -O0 %s -o %t && %run %t` Additional RUN lines cover 1 further compile/link/run step(s). No FileCheck patterns are embedded in this file.
