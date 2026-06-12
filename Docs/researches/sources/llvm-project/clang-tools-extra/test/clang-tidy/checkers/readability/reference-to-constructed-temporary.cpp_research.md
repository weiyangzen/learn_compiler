# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/reference-to-constructed-temporary.cpp

## Purpose
Tests `readability-reference-to-constructed-temporary`, warning when a reference variable extends the lifetime of a just-constructed temporary and a value variable would be clearer.

## Important APIs/Data Structures
Defines simple types with and without constructors and binds `const` and non-const references to temporary objects.

## Control Flow
Each positive declaration binds a reference directly to a temporary construction. The check emits a diagnostic naming the variable and temporary type. There are no fix-its in this fixture.

## Dependencies
Requires C++11-or-later mode and clang lifetime/temporary construction analysis.

## Integration Points
Focused regression coverage for a diagnostic-only readability check around temporary lifetime extension.

## Risks
Reference lifetime extension is legal and sometimes intentional. Over-reporting could annoy users, while under-reporting misses confusing local declarations.

## Test/Build Signals
Passing requires 4 expected warnings from the C++11-or-later clang-tidy run.
