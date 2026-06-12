# Research: sources/llvm-project/clang-tools-extra/clangd/ConfigProvider.cpp

## Purpose
This file implements config providers that load, cache, combine, and apply clangd configuration fragments from YAML files. It supports a single absolute config file, ancestor-relative project config files, provider composition, and final per-file `Config` construction.

## Important APIs and Data Structures
`FileConfigCache` is an internal `FileCache` subclass that stores compiled fragments for one YAML file and knows the associated directory. Implemented factory APIs are `Provider::fromYAMLFile()`, `Provider::fromAncestorRelativeYAMLFiles()`, and `Provider::combine()`. `Provider::getConfig()` builds the resolved `Config`. Internal provider classes are `AbsFileProvider`, `RelFileProvider`, and `CombinedProvider`.

## Control Flow
For absolute files, `AbsFileProvider::getFragments()` asks its `FileConfigCache` to read if stale, parse YAML fragments, stamp directory/trust metadata, compile them, and return cached compiled fragments. For ancestor-relative files, `RelFileProvider` computes all absolute parent directories of `Params.Path`, creates one cache per ancestor/config path under a mutex, then reads caches from outermost to innermost so nearer configs apply later. `CombinedProvider` concatenates fragments from its providers in declared order. `Provider::getConfig()` starts from a default `Config` and applies each compiled fragment to it.

## Dependencies
The implementation depends on `Config`, `ConfigFragment`, `ConfigProvider`, `FileCache`, path helpers, `ThreadsafeFS`, tracing, LLVM path/string utilities, mutexes, and freshness timestamps from provider params.

## Integration Points
This is the runtime loading layer between config files and feature-facing `Config::current()`. Clangd server/scheduler code can create providers for user config, project `.clangd` files, command-line/LSP fragments, combine them, and query per-file configs. `FileConfigCache` delegates parsing to `Fragment::parseYAML()` and semantic compilation to `Fragment::compile()`.

## Risks
Cache invalidation depends on `Params.FreshTime` and `FileCache` behavior. Ancestor cache map insertion is protected by a mutex, but individual file cache reads rely on `FileCache`'s own thread safety. Provider order controls override semantics; reversing ancestor order would change config behavior. Empty `Params.Path` disables ancestor-relative lookup. Trust flags must be passed correctly because compiled fragments enforce security-sensitive options such as remote index server config.

## Test and Build Signals
Tests should cover absolute file loading, project ancestor discovery, outer-to-inner application order, cache refresh after file changes, missing/empty files, parse diagnostics, trusted/untrusted propagation, combined provider order, and empty path behavior. Build drift may arise from `FileCache`, path, or config fragment API changes.
