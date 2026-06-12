# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/inconsistent-declaration-parameter-name.cpp

## Purpose
This is the main test for `readability-inconsistent-declaration-parameter-name`. It validates warning grouping, notes, and fix-it notes across repeated declarations, visible definitions, member functions, special members, templates, specializations, macros, and variadic templates.

## Important APIs/Data Structures
Fixtures include `consistentFunction`, several `inconsistentFunction` forms, `Struct::inconsistentFunction`, `SpecialFunctions`, free and member function templates, class template members, explicit specializations, macro-generated `S::f`, and variadic template specializations.

## Control Flow
Runtime behavior is incidental. The checker groups redeclarations and definitions by canonical function, compares parameter names, chooses definitions or primary templates as reference points, emits notes for differing parameters, and applies fix-it notes when safe.

## Dependencies
The test depends on `%check_clang_tidy`, `--fix-notes`, and `-fno-delayed-template-parsing`.

## Integration Points
It is the core integration fixture for declaration-chain analysis in clang-tidy. It covers free functions, class members, constructors, assignment operators, templates, explicit specializations, and variadic packs.

## Risks
Declaration matching can over-report when names are intentionally omitted or macro-generated. Template specialization comparison is especially sensitive because primary template names and specialization parameter names are both visible.

## Test/Build Signals
`CHECK-MESSAGES` verifies warnings and notes; `CHECK-FIXES` verifies note-driven replacements on declarations that should adopt definition parameter names.
