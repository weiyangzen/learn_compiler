# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-member-decl-usage.cpp

## Purpose
This test checks that member renames produced by `readability-identifier-naming` propagate from declarations to uses. It stresses constructors, destructors, member initializers, derived classes, templates, dependent base lookup, and method renames.

## Important APIs/Data Structures
Fixtures include `Foo`, `FooBar`, `TempTest`, local `std::vector` stubs in `Bug41122`, `Bug29005::Foo`, `CtorInits::Container`, and template structs `A0`, `A1`, `A2`, `DependentBase`, and `Derived`.

## Control Flow
The file's runtime flow is simple member access and assignment. The important control flow is the rename graph: a member declaration such as `bar_baz` becomes `BarBaz`, then constructor initializers, destructor calls, `this->` accesses, qualified `Foo::` accesses, object member expressions, and dependent member references are rewritten.

## Dependencies
The test depends on `%check_clang_tidy`, inline naming options, and `-fno-delayed-template-parsing`. It enables `AggressiveDependentMemberLookup`.

## Integration Points
It integrates the naming checker with AST-based reference finding and fix-it generation. It is a regression fixture for bugs involving member use sites and template-dependent contexts.

## Risks
Rename propagation can miss dependent references or rewrite the wrong identifier when a parameter shadows a member. Constructor initializer rewrites and qualified out-of-line template bodies are particularly sensitive.

## Test/Build Signals
`CHECK-MESSAGES` asserts declaration diagnostics. `CHECK-FIXES` verifies propagated rewrites at declarations and all relevant use sites.
