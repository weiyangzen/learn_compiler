# Research: sources/llvm-project/clang/test/SemaOpenACC/no-empty-pqr-list.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/no-empty-pqr-list.cpp`
Parser diagnostics for empty OpenACC clause argument lists across compute, data, executable, loop, declare, routine, cache, and combined constructs. It systematically checks that clauses like `wait()`, `num_gangs()`, `copy()`, `private()`, `reduction(+:)`, `device_type()`, `gang()`, `tile()`, and similar forms produce `expected expression` or `expected identifier` rather than silently accepting empty lists. The file’s value is broad parser coverage of many pragma spellings, reducing the chance of grammar regressions in rarely used clauses.
