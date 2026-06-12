# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-prefixsuffixname.cpp

## Purpose
This file tests name-based suppression using `NamePrefixSuffixSilenceDissimilarityThreshold`.

## Important APIs/Data Structures
It includes `std::string`, a dummy `Matrix`, and functions `test1` through `test11` with parameter names sharing or not sharing prefixes/suffixes.

## Control Flow
There is no runtime flow. The checker compares adjacent parameter names to decide whether type-based warnings should be silenced.

## Dependencies
It uses `%check_clang_tidy`, standard `<string>`, and a config that sets the name threshold to `1`.

## Integration Points
The file integrates with name-similarity heuristics layered on top of type-similarity range detection.

## Risks
Name heuristics are subjective and can hide warnings. This test anchors intended behavior for common patterns like `Val1/Val2`, `A/B`, matrix names, and unrelated words.

## Test/Build Signals
Expected warnings appear for names considered dissimilar enough, while obvious prefix/suffix pairs such as `Val1`/`Val2` are silent.
