# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/default-operator-new-on-overaligned-type-cpp17.cpp

## Purpose
This file tests the C++17 behavior of `bugprone-default-operator-new-on-overaligned-type` for an over-aligned type allocated with ordinary `new` and `new[]`.

## Important APIs/Data Structures
It defines `struct alignas(128) Vector` and function `f` allocating one object and an array.

## Control Flow
There is no runtime logic beyond the allocation statements that trigger diagnostics in pre-C++17 modes.

## Dependencies
It depends on `%check_clang_tidy` and direct `clang-tidy` invocations. The direct C++17 runs include `-faligned-allocation` and `--warnings-as-errors='*'`.

## Integration Points
The file checks language-standard gating: C++11/C++14 should warn, while C++17 aligned allocation support should compile cleanly with warnings treated as errors.

## Risks
If the checker does not respect aligned allocation availability, it can produce false positives in C++17. Duplicate direct `RUN` lines make command behavior part of the regression surface.

## Test/Build Signals
The first `RUN` expects warnings for C++11/C++14; the C++17 `clang-tidy` commands must produce no warnings under `--warnings-as-errors='*'`.
