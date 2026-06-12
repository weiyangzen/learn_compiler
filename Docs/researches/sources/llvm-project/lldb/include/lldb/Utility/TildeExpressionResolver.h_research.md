# Research: sources/llvm-project/lldb/include/lldb/Utility/TildeExpressionResolver.h

## Purpose
Declares the interface for resolving shell-style tilde expressions in file paths and for completing possible tilde prefixes.

## Important APIs/Data Structures
`TildeExpressionResolver` defines virtual `ResolveExact` and `ResolvePartial`, plus non-virtual `ResolveFullPath`. `StandardTildeExpressionResolver` supplies the platform-backed implementation.

## Control Flow
Callers resolve a bare tilde expression with `ResolveExact`, collect completion candidates with `ResolvePartial`, or pass a full path to `ResolveFullPath`, which isolates the tilde prefix and substitutes the resolved home directory.

## Dependencies
Uses LLVM `StringRef`, `StringSet`, and `SmallVectorImpl`.

## Integration Points
This interface feeds command-line path expansion, completion, and file APIs that accept user-facing paths.

## Risks
Resolution rules are bash-like but platform behavior may differ, especially for user database lookups. `ResolvePartial` intentionally returns unresolved candidates, so callers must not treat completion output as filesystem paths until exact resolution is applied.

## Test/Build Signals
Tests should cover `~`, `~user`, unknown users, paths with separators, and partial completions. Build signals are mostly virtual method signature compatibility.
