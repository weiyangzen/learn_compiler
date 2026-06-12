# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-extra.cpp

## Purpose
This large supplemental test covers `modernize-loop-convert` edge cases not concentrated in the basic file: aliasing, naming conflicts, free begin/end, nested iterators, single-iterator loops, macro interactions, templates, lambda captures, initializer-list access, and historical bug cases.

## Important APIs/Data Structures
- RUN includes `%S/Inputs/loop-convert` for custom iterator/container fixtures.
- Namespaces include `Dependency`, `NamingAlias`, `NamingConlict`, `FreeBeginEnd`, `Nesting`, `SingleIterator`, `Macros`, `Templates`, `Lambdas`, and `InitLists`.
- Macros such as `MAX`, `DEF`, `TWO_PARAM`, and `THREE_PARAM` test fix-it safety across macro boundaries.
- Free `begin`/`end` overloads and templated containers test ADL-based range support.

## Control Flow
The file is organized as independent scenarios. It begins with dependency and aliasing concerns, then validates generated name conflict resolution, then tests ADL/free begin-end conversion, nested iterator references, complex single-iterator loops, macro-safe behavior, template instantiation, lambda index captures, and initializer-list member access.

## Dependencies
It depends on the `Inputs/loop-convert` fixture directory. Otherwise the fixtures are local and compiled through the clang-tidy test harness.

## Integration Points
This file stresses loop-convert integration with name lookup, identifier generation, macro source locations, ADL, templates, lambda capture rewriting, nested scopes, and initializer syntax.

## Risks
This is a high-risk regression surface because many cases are syntactically convertible but semantically unsafe. Common risks include capture list breakage, replacing macro-expanded code, colliding with identifiers or keywords, and choosing the wrong range expression when begin/end are found by ADL.

## Test/Build Signals
The RUN line is `%check_clang_tidy %s modernize-loop-convert %t -- -- -I %S/Inputs/loop-convert`. Passing requires a large set of targeted warnings and fixes while preserving no-fix cases.
