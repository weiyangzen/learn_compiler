# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-with-macro.cpp

## Purpose
This test verifies custom macro spellings for `modernize-use-override` and `final`.

## Important APIs/Data Structures
Macros define `OVERRIDE`, `FINAL`, `ABSTRACT`, and helper attribute spellings. `Base` and `SimpleCases` provide virtual methods, pure virtuals, const methods, and already annotated methods.

## Control Flow
The check runs with `OverrideSpelling: 'OVERRIDE'` and `FinalSpelling: 'FINAL'`. Diagnostics should mention these spellings and fixes should insert `OVERRIDE` instead of the literal keyword.

## Dependencies
It depends on macro visibility, custom spelling options, virtual override analysis, and fix placement around pure-specifiers and attributes.

## Integration Points
The file integrates project-style macro annotation with the core override fixer.

## Risks
Using an undefined or wrong spelling would break project style or compilation. Placement around `= 0`, `ABSTRACT`, `const`, and existing macro annotations is sensitive.

## Test/Build Signals
Passing requires warnings and fixes using `OVERRIDE`, plus removal of redundant `virtual` where an `OVERRIDE` macro is already present.
