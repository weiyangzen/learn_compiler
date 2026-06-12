# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-implicits.cpp

## Purpose
This C++17-or-later test is the main implicit-conversion matrix for `bugprone-easily-swappable-parameters`.

## Important APIs/Data Structures
It includes arrays, array references, numeric types, scoped and unscoped enums, typedefs, user-defined constructors and conversion operators, pointer wrappers, base/derived conversion fixtures, noexcept function pointers, and template conversion operators.

## Control Flow
Many functions either explicitly call themselves with swapped arguments or provide no-warning controls for one-way, ambiguous, multi-step, incomplete, pointer, or template-only conversions.

## Dependencies
It uses `%check_clang_tidy` in C++17-or-later mode with `ModelImplicitConversions: 1`.

## Integration Points
The file probes implicit conversion graph modeling, note emission for constructors/operators, typedef spelling, array parameter adjustment, explicit specialization handling, pointer and function-pointer conversions, and conservative limits for template magic.

## Risks
Over-modeling conversions can create false positives for ambiguous or multi-step cases. Under-modeling user-defined two-way conversions can miss real swappability.

## Test/Build Signals
Expected diagnostics include "convertible types" warnings plus detailed conversion-path notes and notes pointing to converting constructors or conversion operators.
