# Research: sources/llvm-project/clang/include/clang/Tooling/Tooling.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Tooling.h`
- Purpose: main public standalone-tooling API: action factories, single-invocation helpers, AST builders, `ToolInvocation`, and `ClangTool`.
- Important symbols: `ToolAction`, `FrontendActionFactory`, `newFrontendActionFactory` overloads, `runToolOnCode*`, `buildASTFromCode*`, `ToolInvocation`, `ClangTool`, `getAbsolutePath`, `addTargetAndModeForProgramName`, `addExpandedResponseFiles`, `newInvocation`.
- Dependencies: AST/frontend driver types, compilation database, VFS/file management, argument adjusters, diagnostics, driver compilation.
- Integration role: primary orchestration layer used by standalone clang-based tools, tests, editors, and refactoring utilities.
- Risks/study notes: command-line semantics and builtin-header discovery depend on `CommandLine[0]` and `ToolName`; virtual-file mapping and argument adjustment are core extension points. `ClangTool` shares `FileManager` across TUs, which affects caching and virtual file lifetime.
