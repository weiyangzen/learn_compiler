# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-len3.cpp

## Purpose
This file verifies the `MinimumLength: 3` option for `bugprone-easily-swappable-parameters`.

## Important APIs/Data Structures
The test defines `add`, `magic`, and `multipleDistinctTypes` with adjacent runs of similar parameter types.

## Control Flow
There is no meaningful runtime control flow. The key behavior is whether adjacent runs shorter than three are ignored.

## Dependencies
It uses `%check_clang_tidy` with a custom config.

## Integration Points
The file checks range-length filtering after type grouping and range splitting across distinct adjacent type groups.

## Risks
Off-by-one errors in range length can either warn on two-parameter functions or miss longer swappable groups.

## Test/Build Signals
The `RUN` line sets `MinimumLength: 3`. `add` is silent, while four-int and three-double/int groups warn.
