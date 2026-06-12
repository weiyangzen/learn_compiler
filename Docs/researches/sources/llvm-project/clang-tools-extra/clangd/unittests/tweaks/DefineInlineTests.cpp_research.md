# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/DefineInlineTests.cpp

## Purpose
This file tests the `DefineInline` tweak, which moves an out-of-line function definition into its declaration location, usually a header or class body, while rewriting references so the moved body remains valid.

## Important APIs/data structures
It uses `TWEAK_TEST(DefineInline)`, `TweakTesting` helpers, `ExtraFiles`, `Header`, `ExtraArgs`, edited-file maps, and gMock `FileWithContents` expectations. The tweak operates on function declarations/definitions, templates, namespaces, type locations, declaration references, macro spellings, and inline insertion.

## Control flow
Availability tests select function names/bodies and reject unsupported declarations, missing forward declarations, invisible referenced symbols, template cases, and using-shadow ambiguity. Apply tests move definitions, qualify names relative to the declaration context, rewrite using directives, declarations, type locations, member refs, parameter names, template parameter names, inline namespaces, macro-adjacent semicolons, and edited header files.

## Dependencies
It depends on `TweakTesting.h`, `TestFS.h`, gtest/gmock, and clangd tweak infrastructure.

## Integration points
The tweak integrates AST semantic analysis, source rewriting, header/source edit routing, namespace qualification, macro spelling analysis, and clang-format-sensitive text insertion. It is the inverse of `DefineOutline` for many workflows.

## Risks
Moving code across contexts can change name lookup. The tests target fragile areas: hidden referenced declarations, canonical declaration visibility, template specializations, dependent types, using directives, static members, parameter names declared through macros, comments before semicolons, macro bodies, and when to add `inline`.

## Test/build signals
Passing indicates `DefineInline` only triggers on safe definitions and preserves semantics through exact source rewrites, including cross-file header edits and inline specifier rules.
