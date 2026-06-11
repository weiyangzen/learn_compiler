# Research: sources/llvm-project/clang/test/CodeGenCXX/flatten.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/flatten.cpp`

- Purpose: verifies `[[gnu::flatten]]` on a function causes inlining of a trivial callee at IR emission time.
- Important symbols/config: `f()` and flattened `g()`.
- Dependencies/integration: tests attribute-driven inlining decisions visible in generated IR.
- Risks/study notes: minimal test; absence of a call is the point.
