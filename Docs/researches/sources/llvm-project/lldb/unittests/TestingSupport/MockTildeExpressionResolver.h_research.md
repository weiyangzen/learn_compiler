# Research: sources/llvm-project/lldb/unittests/TestingSupport/MockTildeExpressionResolver.h

## Purpose
This header declares a mockable, deterministic tilde-expression resolver for LLDB unit tests.

## Important APIs/Data Structures
`MockTildeExpressionResolver` derives from `TildeExpressionResolver`. It tracks `CurrentUser` and `UserDirectories`, and exposes methods to add known users, clear state, switch the current user, and override exact and partial resolution.

## Control Flow
The header declares the resolver interface; implementation is provided in the companion `.cpp` file. Consumers construct it with a current user and home directory, then optionally add more users before resolving.

## Dependencies
The header depends on `lldb/Utility/TildeExpressionResolver.h`, `llvm::SmallString`, and `llvm::StringMap`.

## Integration Points
It plugs into LLDB utilities that expand or complete `~` paths, allowing tests to avoid host-specific user data.

## Risks
Because it stores `StringRef`, caller-owned strings need stable lifetime. Assertions in the implementation mean invalid test input can abort in debug builds.

## Test/Build Signals
Compilation failures indicate changes in `TildeExpressionResolver` virtual methods or LLVM string container APIs.
