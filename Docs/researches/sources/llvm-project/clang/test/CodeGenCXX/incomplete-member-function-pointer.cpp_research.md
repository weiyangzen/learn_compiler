# Research: sources/llvm-project/clang/test/CodeGenCXX/incomplete-member-function-pointer.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/incomplete-member-function-pointer.cpp`
- Purpose: verifies member-function-pointer formation works when the parameter type is incomplete at the point of declaration/use.
- Important symbols/config: forward-declared `fake_tuple`, `connection::bar(fake_tuple)`, globals/locals taking `&connection::bar`.
- Dependencies/integration: compile-only smoke test (`-emit-llvm-only`).
- Risks/study notes: narrow regression against crashes in incomplete-type handling for member pointer types.
