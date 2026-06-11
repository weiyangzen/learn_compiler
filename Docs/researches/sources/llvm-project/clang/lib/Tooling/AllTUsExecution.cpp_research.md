# Research: sources/llvm-project/clang/lib/Tooling/AllTUsExecution.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/AllTUsExecution.cpp`
Purpose: implements a `ToolExecutor` plugin that runs one frontend action over every file in a compilation database, in parallel. Important symbols: `AllTUsToolExecutor`, thread-safe `ToolResults` wrapper, CLI opts `filter` and `execute-concurrency`, `execute`, and `AllTUsToolExecutorPlugin`. Dependencies/integration: uses `CommonOptionsParser`, `ClangTool`, `ToolExecutorPluginRegistry`, regex filtering, thread pool, per-thread physical VFS copies, and default syntax/output/dependency-file argument adjusters. Risks/study notes: only exactly one action is supported; errors are accumulated into a single string under mutex. Progress logging and counter increments are serialized; overlay files are mapped into every tool instance.
