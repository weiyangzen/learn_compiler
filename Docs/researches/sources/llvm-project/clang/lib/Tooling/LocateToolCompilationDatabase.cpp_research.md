# Research: sources/llvm-project/clang/lib/Tooling/LocateToolCompilationDatabase.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/LocateToolCompilationDatabase.cpp`

- Purpose: wraps compile commands so the driver executable in argv[0] becomes an absolute path when it can be found on `PATH`.
- Important symbols: `LocationAdderDatabase`, `inferToolLocation`.
- Core logic: for each `CompileCommand`, it skips empty command lines, already-absolute drivers, and explicit relative paths containing separators; otherwise it resolves the program with `llvm::sys::findProgramByName` and rewrites argv[0] if successful.
- Dependencies: `CompilationDatabase`, LLVM path/program utilities.
- Integration role: hardens downstream tool execution by making compiler location explicit, reducing dependency on caller environment at execution time.
- Risks: only rewrites the first token; intentionally leaves relative paths like `bin/clang` untouched; behavior depends on current `PATH`.
- Study notes: very small wrapper, but important when tools replay compile commands in different environments.
