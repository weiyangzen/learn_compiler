# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/RemoveUsingNamespaceTests.cpp

## Purpose
Tests `RemoveUsingNamespace`, which removes top-level `using namespace` declarations and qualifies affected references.

## Important APIs/data structures
Uses `TWEAK_TEST(RemoveUsingNamespace)`, a table of annotated snippets and expected outputs, `apply`, and gmock matchers.

## Control flow
The suite runs many cases through the same apply path, expecting either transformed code or `"unavailable"`. Scenarios cover namespace scopes, nested declarations, conflicts, aliases, member access, templates, macros, and comments.

## Dependencies
Depends on clangd selection/tweak infrastructure, clang name lookup, source replacement rendering, gtest/gmock, and annotated code parsing.

## Integration points
Connects the tweak to namespace qualification logic, reference rewriting, top-level declaration selection, and clangd edit application.

## Risks
Name lookup conflicts and qualification choices are subtle. The file documents known limitations with FIXME comments, especially namespaces containing using-namespace declarations.

## Test/build signals
Exact output comparison gives strong regression signals for rewrite correctness and unavailable cases.
