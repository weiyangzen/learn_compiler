# Research: sources/llvm-project/clang-tools-extra/clangd/tool/ClangdMain.cpp

## Purpose
`ClangdMain.cpp` implements the real clangd process startup and server loop. It parses command-line and environment flags, configures clangd subsystems, supports diagnostic check mode, initializes tracing/logging, creates the LSP transport, and runs `ClangdLSPServer`.

## Important APIs/Data Structures
The exported function is `int clangdMain(int argc, char *argv[])`. Important local types include `RetiredFlag<T>`, `TestScheme`, `FlagsConfigProvider`, and `ErrorResultCode`. Major option groups are compile-command flags, feature flags, protocol/logging flags, miscellaneous flags, and retired hidden flags. Runtime state is captured in `ClangdLSPServer::Options`, `FeatureModuleSet`, `ThreadsafeFS`, combined `config::Provider` stack, `TidyProvider`, project-aware static index, transport wrapper, and optional trace/input mirror streams.

## Control Flow
`clangdMain()` initializes LLVM, targets, stack/signal handling, interrupt shutdown, version printing, and command-line parsing with `CLANGD_FLAGS`. `-lit-test` rewrites several defaults for deterministic tests. It validates worker-thread and ranking-model settings, starts tracing/logging, constructs `ClangdLSPServer::Options`, wires index, completion, preamble, clang-tidy, tweak, config, and filesystem options, and handles `--check` by resolving the target path and calling `check()`. In normal mode it builds feature modules, switches stdin to binary, creates either XPC or JSON transport, optionally wraps path mapping, runs the LSP server, and schedules an abort timeout after shutdown begins.

## Dependencies
The file depends on `ClangdLSPServer`, code-completion options, config providers, feature modules, include-cleaner policy, path mappings, transports, local/remote/static indexes, background index, thread crash reporting, shutdown support, tracing, LLVM command-line support, filesystem utilities, target initialization, and platform-specific memory cleanup via `malloc_trim` when enabled.

## Integration Points
This is the integration hub for editor-facing clangd. It translates CLI flags into `Config` fragments via `FlagsConfigProvider`, loads project/user config providers, combines clang-tidy sources, creates project-aware external indexes from config, exposes a test URI scheme for lit tests, dispatches to `Check.cpp` for `--check`, and passes all configured options into `ClangdLSPServer`.

## Risks
Flag interactions are complex: test mode overrides sync, logging, config, and background-index behavior; remote index and index-file are mutually constrained; path mappings can reject startup; invalid compile-command directories are logged and ignored. Thread count validation must keep sync and async modes coherent. Startup code also owns process-wide settings such as default fallback format style, signal handlers, trace files, and stdin mode.

## Test/Build Signals
Build signals include successful compilation with optional feature macros such as `CLANGD_ENABLE_REMOTE`, `CLANGD_BUILD_XPC`, `CLANGD_DECISION_FOREST`, and `CLANGD_MALLOC_TRIM`. Runtime signals include version/features/platform logs, correct `--check` exit codes, successful JSON or XPC transport startup, LSP shutdown returning zero, lit-test behavior with delimited input, and trace or metrics output when the related environment variables are set.
