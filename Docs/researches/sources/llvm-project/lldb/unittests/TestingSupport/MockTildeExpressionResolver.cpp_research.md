# Research: sources/llvm-project/lldb/unittests/TestingSupport/MockTildeExpressionResolver.cpp

## Purpose
This file implements a deterministic `TildeExpressionResolver` for tests that need controlled user-home expansion and completion.

## Important APIs/Data Structures
`MockTildeExpressionResolver` stores a current user and an `llvm::StringMap` from user names to home directories. It implements `AddKnownUser`, `Clear`, `SetCurrentUser`, `ResolveExact`, and `ResolvePartial`.

## Control Flow
Construction registers the current user. `ResolveExact` strips the leading tilde, resolves an empty expression to the current user's directory, or looks up a named user. `ResolvePartial` strips the tilde and inserts matching qualified user names into the output set.

## Dependencies
The implementation uses `MockTildeExpressionResolver.h`, `llvm/ADT/STLExtras.h`, and `llvm/Support/Path.h`.

## Integration Points
LLDB path and command tests can inject this resolver instead of relying on host account databases.

## Risks
Inputs are guarded by assertions rather than recoverable errors; tests must avoid path separators and malformed expressions. Stored `StringRef` values must outlive resolver use.

## Test/Build Signals
Failures usually indicate changed tilde resolver contracts or incorrect completion/exact-match expectations in consumers.
