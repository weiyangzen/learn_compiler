# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/tweaks/AddUsingTests.cpp

## Purpose
This file tests the `AddUsing` clangd tweak, which replaces a qualified name use with an unqualified spelling and inserts an appropriate `using` declaration.

## Important APIs/data structures
The test uses `TWEAK_TEST(AddUsing)`, `TweakTesting` helpers (`EXPECT_AVAILABLE`, `EXPECT_UNAVAILABLE`, `apply`), `Config::Style.FullyQualifiedNamespaces`, `WithContextValue`, `ExtraFiles`, `ExtraArgs`, and edited-file maps.

## Control flow
`Prepare` checks tweak availability across qualified function/type/enum references, member references, macros, banned namespaces, typo corrections, and header files. `Apply` iterates source/expected pairs, sets up `test.hpp`, applies the tweak, and compares exact rewritten source.

## Dependencies
It depends on clangd tweak test infrastructure, config context support, LLVM string maps/refs, and gtest.

## Integration points
The tests exercise tweak interaction with clangd configuration, AST selection, include/header context, namespace scopes, macros, using aliases, using namespace directives, lambdas, out-of-line definitions, templates, and typo correction.

## Risks
Insertion location and qualification style are fragile. The tweak must not trigger in headers, banned namespaces, class member qualifiers, macro-only cases, or unsupported dependent contexts. It must avoid introducing ambiguity while preserving `::` style when existing using declarations suggest it.

## Test/build signals
Passing indicates `AddUsing` is available only for supported selections and produces exact edits for namespace, function, type, enum, template, macro-argument, and typo-correction scenarios.
