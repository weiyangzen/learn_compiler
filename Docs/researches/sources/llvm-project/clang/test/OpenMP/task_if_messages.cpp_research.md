# Research: sources/llvm-project/clang/test/OpenMP/task_if_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_if_messages.cpp`
- Purpose: Sema/parser coverage for `task if(...)`, including malformed expressions, duplicate `if` clauses, and directive-name modifiers such as `task:`.
- Important configuration: runs for OpenMP 4.5 and default behavior under both `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: template `tmain`, `foobool`, incomplete `S1`, and uninitialized local `cond` used for warning coverage.
- Integration role: checks clause grammar and the rule that a `task`-modified `if` restricts additional `if` usage on the same directive.
- Risks/study notes: pairs naturally with `task_if_codegen.cpp`; semantic differences around modifier handling are the main thing to trace in Sema.
