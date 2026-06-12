# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/SIMDIntrinsicsCheck.h

## Purpose
This public declaration detects architecture-specific SIMD intrinsic usage and suggests portable alternatives when known. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 40 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`, `"llvm/ADT/SmallString.h"`
- declares `class SIMDIntrinsicsCheck : public ClangTidyCheck`
- stores state/configuration fields: `const bool Suggest;`

## Control flow
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- source-level include dependency `"llvm/ADT/SmallString.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired implementation is expected to define `SIMDIntrinsicsCheck` behavior and module registration includes this header.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/SIMDIntrinsicsCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
