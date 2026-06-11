# Research: sources/llvm-project/clang/include/clang/Tooling/CompilationDatabase.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/CompilationDatabase.h`
- Core abstraction for retrieving compile commands per source file, plus several helpers/wrappers and a `FixedCompilationDatabase` implementation.
- Important pieces: `CompileCommand` data model, authoritative loading/autodetect entry points, default enumerable API, `transferCompileCommand`, and wrappers for inferring missing commands/target+mode/tool path/response-file expansion.
- Integration/risk: tooling correctness depends heavily on command fidelity; heuristic fields and inference wrappers explicitly distinguish guessed from authoritative commands.
