# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/sizeof-container.cpp

## Purpose
This C++ test validates `bugprone-sizeof-container`, which warns when `sizeof(container)` is used where `.size()` was likely intended.

## Important APIs and Data Structures
Important structures are custom `string`, `std::string`, `std::vector`, fake containers, `std::bitset`, `std::array`, and array-size macros. A template `g` verifies that generic `sizeof(t)` is not diagnosed.

## Control Flow
The test warns on `sizeof` applied to real container objects and container expressions, while accepting types, scalar variables, fake containers without public const `size()`, bitset, array, raw arrays, and array-size idioms.

## Dependencies
It depends on C++ declarations from `<string>` and `<vector>`, plus local stand-ins for selected standard types.

## Integration Points
It integrates container-like type detection with `sizeof` expression matching.

## Risks
Risks include treating every type with a `size()` member as a container, warning on array-size macros, or missing temporary container expressions.

## Test/Build Signals
Signals are warnings on `string`, `std::string`, and `std::vector` object `sizeof` expressions and silence on all accepted examples.
