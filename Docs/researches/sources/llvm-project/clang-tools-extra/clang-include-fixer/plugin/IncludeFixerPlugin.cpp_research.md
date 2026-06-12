# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/plugin/IncludeFixerPlugin.cpp

## Purpose
This file adapts clang-include-fixer to Clang's plugin action interface, wiring a YAML symbol index into Sema recovery.

## Important APIs and Data Structures
It defines `ClangIncludeFixerPluginAction`, an `ASTConsumerManagerWrapper`, a shared `SymbolIndexManager`, and an `IntrusiveRefCntPtr<IncludeFixerSemaSource>`. It parses plugin args `-db=` and `-input=`.

## Control Flow
Construction creates the symbol manager and Sema source. `ParseArgs` chooses a YAML symbol index from `-input` or by searching from the first input file's directory for `find_all_symbols_db.yaml`, then adds a lazy index factory. `CreateASTConsumer` installs the external Sema source, records the file/compiler instance, and returns a wrapper that keeps the symbol manager alive. `ExecuteAction` intentionally does nothing.

## Dependencies
It depends on include-fixer core headers, `YamlSymbolIndex`, Clang frontend/plugin/Sema APIs, `ParseAST`, and LLVM path utilities.

## Integration Points
The registration at the bottom exposes the plugin name `clang-include-fixer`. It integrates with Clang Sema by setting an external Sema source rather than running a separate frontend action.

## Risks
Only YAML DB mode is meaningfully implemented; unknown `-db` values can produce a null index. The code dereferences `ErrorOr` through `std::move(*SymbolIdx)` without explicit error reporting in the local lambda.

## Test/Build Signals
Plugin tests should verify argument parsing, default database discovery, Sema source installation, and registration under `FrontendPluginRegistry`.
