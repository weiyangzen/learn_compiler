# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/parent-virtual-call.cpp

## Purpose
This C++ test validates `bugprone-parent-virtual-call`, which warns when an override calls a grandparent virtual method while an intermediate parent override exists.

## Important APIs and Data Structures
The important data structures are class hierarchies rooted at `A`, then `B`, `C`, `D`, plus namespace-qualified variants and aliases. Important members are virtual `virt_1`/`virt_2`, non-virtual `non_virt`, and static `stat`.

## Control Flow
The test first proves direct-parent qualified calls do not warn, then checks `C` and deeper subclasses calling `A::virt_1` or `B::virt_1` when the immediate parent should be named. It also covers aliases, typedefs, macros, namespaces, non-virtual calls, static calls, and fix-it spelling.

## Dependencies
It depends on normal C++ semantic analysis of virtual overrides and qualified member expressions.

## Integration Points
It integrates the checker with class hierarchy lookup, type aliases, macro-expanded qualifiers, and clang-tidy fix generation.

## Risks
Risks include suggesting the wrong intermediate base in diamond or namespace cases, warning on non-virtual/static methods, or producing fixes that break alias/macro source ranges.

## Test/Build Signals
Signals are `%check_clang_tidy` diagnostics on grandparent qualified virtual calls and `CHECK-FIXES` replacing the qualifier with the correct parent type.
