# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-casting.cpp

## Purpose
Broad test for `readability-redundant-casting`, identifying explicit casts that cast an expression to its own type or otherwise add no semantic value.

## Important APIs/Data Structures
Uses `static_cast`, `const_cast`, `reinterpret_cast`, C-style and functional casts, typedefs, aliases, templates, non-type template parameters, macros, overloaded conversion operators, and C++20-specific cases.

## Control Flow
Multiple RUN lines vary standards and options: macro handling, alias ignoring, and implicit-cast ignoring. Positive casts expect warnings/fixes; negative casts preserve needed conversions or alias distinctions.

## Dependencies
Requires `<cstdint>`, `<cstddef>`, C++11 through C++20 parsing, delayed-template parsing disabled, and clang semantic cast analysis.

## Integration Points
Central regression fixture for redundant-casting matcher logic and configurable suppression behavior.

## Risks
Casts can affect overload resolution, value category, cv-qualification, and alias readability. Removing a cast incorrectly can change behavior even if canonical types look equal.

## Test/Build Signals
Passing requires all configured RUN lines and suffixes to match diagnostics, notes, and fixes.
