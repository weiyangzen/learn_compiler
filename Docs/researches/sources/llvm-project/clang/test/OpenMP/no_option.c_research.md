# Research: sources/llvm-project/clang/test/OpenMP/no_option.c

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/no_option.c`
- Purpose: sanity test showing OpenMP pragmas do not cause diagnostics when OpenMP is not enabled.
- Important symbols/config: contains `threadprivate(a, b)` and `parallel` pragmas, but `RUN:` omits `-fopenmp`; `expected-no-diagnostics`.
- Dependencies/integration/risk: parser/diagnostic behavior only. The undeclared `b` is intentionally tolerated because pragmas are ignored without OpenMP mode.
