# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/Annotations.h

## Purpose
`Annotations.h` declares a clangd test helper that adapts `llvm::Annotations` to return LSP protocol positions and ranges instead of raw byte offsets.

## Important APIs/Data Structures
`class Annotations : public llvm::Annotations` exposes inherited constructors and declares methods for single and multiple points/ranges, each optionally carrying payloads. Return types are clangd `Position`, clangd `Range`, and vectors of those types paired with `llvm::StringRef` payloads.

## Control Flow
The header has no implementation control flow. Consumers construct `Annotations` from annotated source text and call the methods declared here; `Annotations.cpp` performs the offset-to-LSP conversion.

## Dependencies
The header depends on clangd `Protocol.h` for `Position` and `Range`, and `llvm/Testing/Annotations/Annotations.h` for parsing annotated test source.

## Integration Points
This is the common test-facing annotation API for clangd unit tests. It is used by AST, xref, completion, call hierarchy, LSP, server, tweak, and formatting tests to express cursor points and expected source ranges in source snippets.

## Risks
Because this class shadows names from `llvm::Annotations` with protocol-returning variants, accidental use of the base offset API can create coordinate mismatches. Payload string refs are tied to the lifetime of the underlying annotation storage, so tests must keep the `Annotations` object alive.

## Test/Build Signals
Successful build of `ClangdTests` validates the declarations against `Annotations.cpp`. Practical validation is broad use across unit tests that compare clangd protocol `Position` and `Range` values.
