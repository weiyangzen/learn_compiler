# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_collapse_messages.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_collapse_messages.cpp`
Purpose: clause diagnostics for `collapse(...)` on `master taskloop`. It verifies syntax, integral constant expression requirements, positivity, duplicate-clause rejection, and the required number of immediately following loops.
Important symbols/configuration: templated `tmain<T,S,N,ST>` and non-template `main`, with `foobool`, `S1`, and both language-standard variants. Several tests explicitly expect “expected N for loops” notes/errors tied to the `collapse` value.
Dependencies/integration: combines clause parsing and constant evaluation with loop-nest shape validation in OpenMP Sema. Recovery tests ensure malformed clauses still produce structurally meaningful errors.
Risks/study notes: useful when changing collapsed-loop counting or parser recovery. A lot of value is in the note/error pairing that threads the collapse count into the follow-up diagnostic.
