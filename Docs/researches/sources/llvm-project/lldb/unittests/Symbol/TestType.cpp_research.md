# Research: sources/llvm-project/lldb/unittests/Symbol/TestType.cpp

## Purpose
This file tests name parsing and query matching behavior in LLDB's symbol `Type` layer. It focuses on splitting C++ type names into scopes and basenames, type-query option flags, and compiler-context pattern matching.

## Important APIs/Data Structures
Important types are `Type::ParsedName`, `Type::GetTypeScopeAndBasename`, `TypeQuery`, `TypeQueryOptions`, `CompilerContext`, and `CompilerContextKind`. Gmock matchers wrap `TypeQuery::ContextMatches` with normal, ignore-module, and strict-namespace modes.

## Control Flow
`GetTypeScopeAndBasename` is tested against simple names, qualified names, leading global scope, elaborated `struct` names, templates, nested iterator types, and invalid strings. `TypeQueryFlags` mutates `find one`, `ignore modules`, and `strict namespaces` options and checks the resulting booleans. `CompilerContextPattern` constructs module, namespace, class/struct, enum, and any-type contexts and verifies matching behavior across exact contexts, ignored module prefixes, any-type matching, anonymous namespaces, and strict namespace checks.

## Dependencies
The file depends only on `lldb/Symbol/Type.h`, LLDB enum headers, gtest, and gmock. It does not require object-file plugins or external fixtures.

## Integration Points
The tested behavior feeds type lookup, expression evaluation, and debug-info type matching where user-supplied type names must be matched against compiler contexts. Module-ignoring and namespace-strict modes affect how broad or precise type lookup can be.

## Risks
C++ template name parsing can regress around nested `::` tokens inside template arguments. Anonymous namespace handling and module elision are policy-heavy and can change lookup results in ways that only appear with complex compiler contexts. The `AnyType` matching rules must continue to accept class/struct and enum contexts without accidentally accepting unrelated names.

## Test/Build Signals
Passing tests indicate that type-name parsing handles common C++ syntax, invalid scoped strings are rejected, query flags preserve their intended dependencies, and compiler-context matching obeys module and namespace options.
