# Research: sources/llvm-project/clang/test/OpenMP/taskwait_depend_messages.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskwait_depend_messages.cpp`
- Purpose: negative diagnostics for `taskwait depend(...)` syntax and semantic constraints, split between OpenMP 5.0 and 5.1.
- Important symbols/config: `main` defines helper `vector`, vector-type `V`, forward-declared `S1`, and an intentionally invalid `auto arr = x;`; cases cover missing parentheses/colons, unsupported dependence types, forbidden `mutexinoutset` on `taskwait`, malformed and non-addressable expressions, incomplete types, array section parsing, negative/zero lengths, and unknown-bound array behavior.
- Integration/risk/study notes: this file is highly diagnostic-text-sensitive and version-sensitive, especially where OpenMP 5.1 adds `inoutset`; it is best studied as a checklist of what constitutes a legal taskwait dependency locator.
