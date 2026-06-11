# Research: sources/llvm-project/clang/lib/Driver/CreateASTUnitFromArgs.cpp

Source group: `group-004898-e826acc9f9c2`
Grouped report: `Docs/researches/groups/group-004898-e826acc9f9c2_research.md`

## `sources/llvm-project/clang/lib/Driver/CreateASTUnitFromArgs.cpp`
- Purpose: Utility entry point for constructing an `ASTUnit` from driver-style command-line arguments.
- Important symbols/config: `CreateASTUnitFromCommandLine` builds a `CompilerInvocation`, applies remapped files and preprocessor toggles, overrides `ResourceDir`/`ModuleFormat`, creates `ASTUnit` state, wraps VFS via `createVFSFromCompilerInvocation`, and calls `LoadFromCompilerInvocation`.
- Dependencies: `CreateInvocationFromArgs`, `CompilerInvocation`, `ASTUnit`, `PCHContainerOperations`, `ModuleCache`, LLVM crash recovery.
- Integration role: Adapts full driver args into the AST/preamble infrastructure used by tooling. It is a bridge from command-line semantics to reusable in-process AST state.
- Risks: If no VFS is provided, it defaults to the physical FS; preamble temp files are still on a real FS even with custom VFS overlays; failed parses can optionally return an `ErrAST` carrying diagnostics instead of a usable AST.
- Study notes: This is tooling-facing glue, not driver execution. The sequencing around captured diagnostics and crash recovery explains why the method is relatively long.
