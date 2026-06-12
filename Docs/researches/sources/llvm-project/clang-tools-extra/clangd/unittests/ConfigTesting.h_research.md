# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ConfigTesting.h

## Purpose

This header provides shared testing utilities for clangd configuration tests. It captures LLVM source-manager diagnostics into clangd-style structures and exposes matchers/converters used by config parser/provider/compiler tests.

## Important APIs and Data Structures

- `CapturedDiags` owns collected `Diagnostics` and `Files`.
- `CapturedDiags::callback()` returns a diagnostic callback compatible with config parsing and compilation.
- `CapturedDiags::Diag` stores `Message`, `Kind`, `Position`, and optional `Range`.
- Matchers `diagMessage`, `diagKind`, `diagPos`, and `diagRange` support concise gmock expectations.
- `toPosition()` and `toRange()` convert `llvm::SMLoc`/`llvm::SMRange` through an `llvm::SourceMgr` into LSP-style `Position`/`Range`.

## Control Flow

The callback records a filename when it changes, ignores diagnostics below warning severity, then copies warning/error data into stable owned storage. If a diagnostic has ranges, the first range is converted into a one-line LSP range. `clear()` resets both diagnostics and file tracking.

## Dependencies

The header depends on clangd `Protocol.h`, LLVM `ScopedPrinter` and `SourceMgr`, gmock, `<functional>`, and `<optional>`.

## Integration Points

This utility is used by `ConfigCompileTests.cpp`, `ConfigProviderTests.cpp`, and `ConfigYAMLTests.cpp` to verify parser/compiler diagnostics without depending on transient LLVM diagnostic storage. It bridges LLVM diagnostic coordinates with clangd protocol coordinates.

## Risks

The source-manager column handling notes a zero-based column bug/quirk, so changes to LLVM coordinate conventions may require updates. Only the first diagnostic range is captured. Notes and remarks affect `Files` but non-warning diagnostics are not added to `Diagnostics`, which is intentional but can surprise new tests.

## Test and Build Signals

This header has no standalone tests in the file, but successful config unittest builds and diagnostic assertions exercise it. Compile failures here would affect all config tests; behavior changes would surface as mismatched diagnostic messages, positions, ranges, or file lists.
