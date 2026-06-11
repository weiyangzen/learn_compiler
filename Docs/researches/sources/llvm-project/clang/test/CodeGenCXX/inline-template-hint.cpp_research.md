# Research: sources/llvm-project/clang/test/CodeGenCXX/inline-template-hint.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inline-template-hint.cpp`
- Purpose: focused check that explicitly inline normal and templated member functions get `inlinehint` under suitable modes.
- Important symbols/config: `A::int_run`, `A::template_run<T>`, used from `bar()`.
- Dependencies/integration: same three inline modes as above; much smaller surface.
- Risks/study notes: complements `inline-hint.cpp` with a simpler positive case.
