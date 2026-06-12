# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/default-operator-new-on-overaligned-type.cpp

## Purpose
This C++11/C++14 test verifies warnings when the default allocation function may under-align over-aligned types.

## Important APIs/Data Structures
The file declares minimal `std::size_t`, `aligned_alloc`, and `free`. `Vector1` is over-aligned without custom allocation, `Vector2` is normally aligned, `Vector3` supplies custom aligned `operator new/delete`, and `Vector4` is not over the default threshold.

## Control Flow
Function `f` allocates each type and an array of `Vector1`. Only `new Vector1` and `new Vector1[2]` are expected to warn.

## Dependencies
The test is standalone and uses `%check_clang_tidy` for C++11 and C++14.

## Integration Points
It checks type alignment queries, custom allocation-function detection, array allocation, and diagnostic text that includes platform-dependent default alignment.

## Risks
Platform default alignment is deliberately regex-matched. The checker must not warn for custom aligned allocation or merely large but not over-aligned objects.

## Test/Build Signals
The `RUN` line runs `%check_clang_tidy %s -std=c++11,c++14 bugprone-default-operator-new-on-overaligned-type %t`; warnings use `{{[0-9]+}}` for implementation-defined alignment.
