# Research: sources/llvm-project/clang/tools/clang-scan-deps/ClangScanDeps.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-scan-deps/ClangScanDeps.cpp`
Purpose: main implementation of dependency scanning for Make, full module graph, and P1689 module-dependency outputs over either a compilation database or a single `--` command. Important symbols: `ParseArgs`, `ResourceDirectoryCache`, `FullDeps`, `P1689Deps`, `getCompilationDatabase`, and `clang_scan_deps_main`; scanning is parallelized via `DependencyScanningTool` workers sharing a `DependencyScanningService`. Dependencies: Clang dependency-scanning service/worker/tooling, driver, JSON compilation DB, LLVM threading/JSON/timer/VFS/program support, and generated `Opts.inc`. Integration role: orchestrates compile-command adjustment, optional resource-dir inference, module-output path computation, scan-task concurrency, and final serialized output. Risks/study notes: command rewriting is intentionally invasive unless `-verbatim-args`; output determinism is handled explicitly in module ordering; concurrent P1689 makefile writes use a static file-stream map; round-trip checking is debug-default and can surface argument canonicalization bugs.
