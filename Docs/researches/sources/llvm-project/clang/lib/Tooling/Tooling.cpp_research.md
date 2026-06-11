# Research: sources/llvm-project/clang/lib/Tooling/Tooling.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Tooling.cpp`
- Purpose: main standalone tooling runtime for building compiler invocations, executing frontend actions, managing VFS overlays, and running tools over compilation database entries or in-memory code.
- Important symbols: driver/invocation helpers `newDriver()`, `getCC1Arguments()`, `newInvocation()`, `getSyntaxOnlyToolArgs()`; `runToolOnCode*()` helpers; path/argument utilities `getAbsolutePath()`, `addTargetAndModeForProgramName()`, `addExpandedResponseFiles()`; `ToolInvocation`; `FrontendActionFactory::runInvocation()`; `ClangTool`; `buildASTFromCodeWithArgs()`.
- Dependencies: Clang driver, diagnostics, compiler frontend, VFS, compilation database, adjusters, `ASTUnit`, and `PCHContainerOperations`.
- Integration: this is the execution backbone used by most tooling/refactoring layers in this subset, including `StandaloneExecution.cpp`.
- Behavior notes: `ClangTool` overlays an in-memory filesystem, applies argument adjusters, injects the resource dir, iterates compile commands per file, and restores working directory afterward. `ToolInvocation` can handle direct `-cc1` invocations or build a driver compilation first.
- Risks: complex environment-sensitive behavior around working directories, response files, offload compilations, and compile command multiplicity. Many errors are surfaced via diagnostics or stderr, not structured results. Some comments call out structural duplication and thread-hostile `chdir` behavior.
- Study notes: for understanding tooling execution, focus on the layering: `ClangTool` prepares commands/filesystems, `ToolInvocation` turns one command into a `CompilerInvocation`, and `FrontendActionFactory` actually runs the action.
