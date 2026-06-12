# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-access-specifiers-check-first-declaration.cpp

## Purpose
Tests `readability-redundant-access-specifiers` with `CheckFirstDeclaration: true`, making first access specifiers in classes/structs eligible for diagnostics when redundant.

## Important APIs/Data Structures
Uses classes, structs, nested structs, and macro-generated access sections. The key data is class default access and explicit `public:`, `private:`, or `protected:` labels.

## Control Flow
The file checks that first declarations matching the default access are diagnosed and fixed, while macro and nested-valid cases remain untouched where needed.

## Dependencies
Depends on clang class layout parsing, access-specifier source ranges, and the check option parser.

## Integration Points
Option-specific companion to the default redundant-access-specifiers test.

## Risks
Class and struct defaults differ, and macro-generated access sections can make fixes unsafe. Enabling first-declaration checks increases false-positive risk if defaults are miscomputed.

## Test/Build Signals
Passing is the `%check_clang_tidy` run with `CheckFirstDeclaration: true` matching expected diagnostics/fixes.
