# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantCastingCheck.h

## Purpose
Declares the check that detects explicit casts to the same type as the source expression.

## Important APIs/Data Structures
`RedundantCastingCheck` derives from `ClangTidyCheck`, overrides matcher registration, checking, option storage, and returns `TK_IgnoreUnlessSpelledInSource` traversal. Configuration fields are `IgnoreMacros`, `IgnoreTypeAliases`, and `IgnoreImplicitCasts`.

## Control Flow
The framework constructs the check, stores options, registers cast matchers, and invokes `check` on matches. The traversal kind restricts analysis to source-spelled nodes, which is important for fix-it ranges.

## Dependencies
Includes `../ClangTidyCheck.h`; uses clang traversal and matcher types through virtual methods.

## Integration Points
Registered as `readability-redundant-casting` in the readability module.

## Risks
Option defaults and traversal kind are part of the behavioral contract. Header changes require matching implementation updates.

## Test/Build Signals
Compile checks validate method signatures. Tests should assert option serialization and source-spelled traversal behavior.
