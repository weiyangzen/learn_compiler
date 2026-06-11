# Research: sources/llvm-project/clang/include/clang/Tooling/StandaloneExecution.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/StandaloneExecution.h`
- Purpose: declares `StandaloneToolExecutor`, a `ToolExecutor` implementation that runs `FrontendAction`s sequentially over selected translation units, effectively wrapping `ClangTool`.
- Important symbols: `ExecutorName`, two constructors (`CompilationDatabase`-based and `CommonOptionsParser`-based), multi-action `execute(...)`, `setDiagnosticConsumer`, `mapVirtualFile`, `getFiles`, `getExecutionContext`, `getToolResults`.
- Dependencies/config: pulls in `ArgumentsAdjusters.h` and `Execution.h`; default execution behavior is documented as chaining strip-output, syntax-only, and strip-dependency-file adjusters. Owns `ExecutionContext`, `InMemoryToolResults`, and optionally `CommonOptionsParser`.
- Integration role: adapter layer for tooling frontends that want `ToolExecutor` abstraction but still rely on `ClangTool` execution and shared `FileManager`.
- Risks/study notes: comment explicitly says this is temporary wrapper design; behavior differences vs. other executors likely concentrate in argument adjustment and result collection. `std::optional<CommonOptionsParser>` implies move-only ownership semantics matter for construction paths.
