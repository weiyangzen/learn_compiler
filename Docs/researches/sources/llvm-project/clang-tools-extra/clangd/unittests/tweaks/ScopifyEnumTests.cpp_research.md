# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/ScopifyEnumTests.cpp

## Purpose
Tests `ScopifyEnum`, which converts unscoped enums to scoped enums and updates enumerator references.

## Important APIs/data structures
Uses `TWEAK_TEST(ScopifyEnum)`, availability macros, `apply`, and input/output source strings with enum value prefixes.

## Control flow
One test checks that the tweak triggers only on unscoped enum definitions. Three apply tests cover prefix removal, prefix plus underscore removal, and no-prefix behavior when qualifying references.

## Dependencies
Depends on C++ enum ASTs, clangd tweak selection, gtest, and the shared harness.

## Integration points
Exercises enum declaration rewriting, enumerator rename heuristics, and reference update integration with clangd replacements.

## Risks
Enumerator prefix heuristics can change visible API names. Reference qualification must avoid missing uses or corrupting unrelated identifiers.

## Test/build signals
Passing tests confirm availability gating and exact transformed enum/reference spelling.
