# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/EnumSizeCheck.cpp

## Purpose
Implements `performance-enum-size`, warning when an enum's inferred base type is larger than needed for its enumerator values.

## Important APIs/Data Structures
Important helpers include matchers for nonempty enums, extern C filtering, anonymous typedef names, numeric min/max constants, and `getNewType` selecting fixed-width integer types.

## Control Flow
Constructor parses `EnumIgnoreList`; matcher finds enum definitions with enumerators outside extern C and ignore regexes. `check` computes current size, min/max enumerator magnitudes, selects a smaller type, and diagnoses if beneficial.

## Dependencies
Depends on AST context type sizing, AST matchers, options utilities, and integer limits.

## Integration Points
Integrated as a C++11 performance check with ignore-list option support.

## Risks
Risks include ABI/layout changes from changing enum base types, signedness edge cases, and platform-dependent type sizes.

## Test/Build Signals
Tests should cover signed/unsigned ranges, zero-only enums, ignored names including anonymous typedef names, extern C exclusion, already-small enums, and diagnostic pluralization.
