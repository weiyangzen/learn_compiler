# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/STLPostfixHeaderMap.cpp

## Purpose
This file provides the hardcoded regex-to-header map that translates implementation and platform header path suffixes into user-facing standard, compiler, and system include names.

## Important APIs and Data Structures
`getSTLPostfixHeaderMap()` returns a pointer to a static `HeaderMapCollector::RegexHeaderMap`. Entries map suffix-style regular expressions such as `bits/stl_vector.h$` or `include/stddef.h$` to headers such as `<vector>` or `<cstddef>`.

## Control Flow
There is no dynamic control flow beyond static initialization. The function returns the address of the process-lifetime map.

## Dependencies
It depends on `STLPostfixHeaderMap.h` and the `RegexHeaderMap` type from `HeaderMapCollector`.

## Integration Points
`FindAllSymbolsMain.cpp` passes this map to `FindAllSymbolsActionFactory`, letting symbol discovery canonicalize implementation headers from libstdc++, Clang intrinsic headers, GNU C headers, and related system headers.

## Risks
The table is maintenance-heavy and platform-specific. Wrong mappings can cause include-fixer to suggest non-owning or unavailable headers. Regex suffixes may match unexpected paths if path conventions change.

## Test/Build Signals
Compilation validates syntax only. Behavioral tests should cover representative C, C++ STL, intrinsic, and GNU header mappings and ensure unmapped paths fall through.
