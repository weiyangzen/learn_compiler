# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-designated-initializers.cpp

## Purpose
This file tests `modernize-use-designated-initializers`, which rewrites aggregate initialization to C++20 designated initializer syntax when fields can be named safely.

## Important APIs/Data Structures
The fixtures include empty and multi-field aggregates, classes with public data, nested aggregates, anonymous structs/unions, inheritance, default member initializers, aliases and typedefs, CTAD `std::array` examples, macros, POD-restricted cases, and single-element aggregate options. The key options are `IgnoreSingleElementAggregates`, `RestrictToPODTypes`, and `IgnoreMacros`.

## Control Flow
Several `RUN` lines execute default behavior, single-element aggregate diagnostics, POD-only mode, and macro-enabled mode. The source then presents aggregate initializers requiring full-list rewrites, partial designated additions, nested field designators such as `.s2.j`, and negative cases that should be left alone.

## Dependencies
The file targets C++20-or-later and disables delayed template parsing. It defines minimal `std::array` machinery locally for CTAD-related negative and positive cases.

## Integration Points
It integrates aggregate analysis, field name resolution, nested aggregate rewriting, alias diagnostics, option-specific filtering, macro diagnostics, and note emission pointing to aggregate definitions. It also tests fix-it formatting without spaces around `=` in many generated designators.

## Risks
Designated initializer rules are stricter than ordinary aggregate initialization: ordering, base classes, anonymous unions, aliases, and nested aggregates can all make a rewrite invalid. Macro-origin initializers and single-field aggregates are usability-sensitive.

## Test/Build Signals
The `RUN` lines invoke `%check_clang_tidy -std=c++20-or-later` with default and option-specific suffixes. Passing requires warnings, notes, and fixes for the expected aggregate initializers under each configuration.
