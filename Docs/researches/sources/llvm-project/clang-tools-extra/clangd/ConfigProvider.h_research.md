# Research: sources/llvm-project/clang-tools-extra/clangd/ConfigProvider.h

## Purpose
Defines clangd's abstract configuration-provider interface. It describes how config fragments are loaded, cached, compiled, combined, and applied to produce a `Config` for a specific file/context.

## Important APIs and Data Structures
`config::Params` carries the file path being configured and a `FreshTime` staleness hint. `DiagnosticCallback` reports `llvm::SMDiagnostic` parse/compile problems. `CompiledFragment` is the ready-to-apply closure that mutates `Config` and returns whether its condition matched. `Provider` is the polymorphic source of compiled fragments.

## Control Flow
Clients create providers through `fromYAMLFile`, `fromAncestorRelativeYAMLFiles`, or `combine`. `getConfig()` asks a provider for relevant compiled fragments through the private virtual `getFragments()`, then applies them to a `Config` using the supplied `Params`.

## Dependencies
Depends on LLVM `StringRef` and `SourceMgr`, standard chrono/string/vector/function types, and forward-declared clangd `Config` and `ThreadsafeFS`.

## Integration Points
Used by clangd config loading from user files, project `.clangd` files, LSP configuration, and command-line policy layers. The factory functions connect this header to YAML-backed providers implemented elsewhere.

## Risks
`getFragments()` must be thread-safe despite caching and file IO. Provider ordering matters because later fragments override earlier settings. `FreshTime` is only a hint, so stale config behavior depends on implementation discipline.

## Test and Build Signals
Build failures would surface where config providers are instantiated or where `Config` application signatures change. Behavioral tests should cover provider composition order, stale cache reuse, diagnostics, and path-conditional fragment application.
