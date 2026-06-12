# Research: sources/llvm-project/clang-tools-extra/clangd/ConfigCompile.cpp

## Purpose
This file translates parsed config fragments into reusable compiled functions that conditionally mutate resolved `Config` objects. It front-loads validation, regex compilation, enum parsing, path normalization, and clang-tidy checks so per-file config lookup is cheap and mostly diagnostic-free.

## Important APIs and Data Structures
The main internal types are `CompiledFragmentImpl` and `FragmentCompiler`. `CompiledFragmentImpl` stores condition functions and apply functions. `FragmentCompiler` contains helpers `compileRegex()`, `makeAbsolute()`, `EnumSwitch`, `compileEnum()`, many `compile()` overloads for fragment blocks, `compileHeaderRegexes()`, `appendTidyCheckSpec()`, and `diag()`. The public implementation is `Fragment::compile(DiagnosticCallback) &&`, returning a `CompiledFragment`.

## Control Flow
`Fragment::compile()` creates a shared implementation object, logs source location/trust, and asks `FragmentCompiler` to compile the fragment. The compiler records path conditions for `If.PathMatch` and `If.PathExclude`, then compiles blocks for compile flags, index, diagnostics, completion, hover, inlay hints, semantic tokens, style, and documentation. Conditions are checked at application time against `Params`; when all pass, captured apply lambdas mutate the target `Config`. Compile-flag remove entries become an `ArgStripper`; add entries insert before `--`; external index config validates trust, source exclusivity, mountpoint path, and disables background indexing under the mountpoint.

## Dependencies
This file depends on resolved `Config`, parsed `ConfigFragment`, config provider `Params`/`CompiledFragment`, `CompileCommands::ArgStripper`, diagnostics normalization, clang-tidy registry/latency helpers, feature logging, path utilities, LLVM regex/source-manager diagnostics, and build flags such as `CLANGD_ENABLE_REMOTE` and `CLANGD_PATH_CASE_INSENSITIVE`.

## Integration Points
`ConfigProvider.cpp` compiles fragments after YAML parsing and caches the resulting compiled functions. The resulting `Config` fields are consumed by command mangling, indexing, diagnostics, include cleaner, completion, hover, inlay hints, semantic tokens, style, and documentation. Diagnostics from this file are reported with source ranges from `Fragment::SourceInfo`.

## Risks
The two-stage model means anything not validated at compile time must silently recover at application time. Path handling differs for user/global vs project config, and `configRelative()` intentionally makes project path conditions only match nested files. Remote index server config is trusted-only and compile-time feature-gated. Lambda captures must own all moved fragment strings/regexes safely. The `Suppress: *` path returns early, so later suppressions in the same block are ignored. Tidy check validation can produce warnings for unknown or slow checks but still needs to produce predictable check specs.

## Test and Build Signals
Tests should cover invalid regex diagnostics, path-match/exclude behavior, relative and absolute path handling, compile flag add/remove/compiler/CDB/builtin headers, external index file/server/none/trust/mountpoint behavior, suppress-all and normalized diagnostic codes, clang-tidy add/remove/options/fast filter warnings, include ignore/header style regexes, every completion/hover/inlay/semantic/documentation enum, and provider merge order. Build failures usually indicate config model or fragment syntax drift.
