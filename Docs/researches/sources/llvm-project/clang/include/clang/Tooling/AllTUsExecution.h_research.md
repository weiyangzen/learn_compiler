# Research: sources/llvm-project/clang/include/clang/Tooling/AllTUsExecution.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/AllTUsExecution.h`
- Declares a `ToolExecutor` that runs actions over all translation units in a compilation database, optionally in parallel.
- `AllTUsToolExecutor` owns `ToolResults`, `ExecutionContext`, overlay virtual files, optional `CommonOptionsParser`, and thread-count settings; `execute` accepts action/adjuster pairs.
- Integration/risk: result keys are expected to deduplicate outputs across TUs, and concurrency is externally configurable via `ExecutorConcurrency` and `Filter`.
