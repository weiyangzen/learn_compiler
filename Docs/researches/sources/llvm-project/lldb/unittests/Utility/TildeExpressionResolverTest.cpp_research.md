# Research: sources/llvm-project/lldb/unittests/Utility/TildeExpressionResolverTest.cpp

## Purpose
Tests tilde expansion using a mock resolver with current-user and named-user home directories.

## Important APIs/Data Structures
TildeExpressionResolver::ResolveFullPath, MockTildeExpressionResolver, llvm::SmallString.

## Control Flow
The test registers James, Jason, and Lars homes, resolves '~', '~/' and named-user paths, then verifies unresolved partial/empty/non-tilde inputs leave the original text unchanged.

## Dependencies
Depends on TestingSupport/MockTildeExpressionResolver.h, lldb/Utility/TildeExpressionResolver.h, llvm/ADT/SmallString.h, and gtest.

## Integration Points
Tilde expansion is used when LLDB accepts user paths in commands and settings; the resolver abstraction allows platform-specific user lookup behind stable parsing behavior.

## Risks
Case and partial-name behavior is exact: '~Jaso' must not match '~Jason'. Path separator behavior is tested only with slash-style paths.

## Test/Build Signals
Single gtest case with positive and negative expansion assertions.
