# Research: sources/llvm-project/clang/test/CodeGenCXX/implicit-instantiation-1.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/implicit-instantiation-1.cpp`
- Purpose: ensures only needed template members are implicitly instantiated and emitted.
- Important symbols/config: template `X<T>` with members `f`, `g`, `h`; `foo` calls a subset on `X<int>` and `X<float>`.
- Dependencies/integration: test uses `grep` on emitted IR rather than `FileCheck`; counts symbol occurrences and absence.
- Risks/study notes: lean instantiation-coverage test; protects against over-instantiation of unused members.
