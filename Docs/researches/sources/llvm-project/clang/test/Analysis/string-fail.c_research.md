# Research: sources/llvm-project/clang/test/Analysis/string-fail.c

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/string-fail.c`
- Purpose: XFAIL regression bucket for `strnlen` reasoning that is believed semantically correct but currently exceeds analyzer precision.
- Important config/symbols: tests liveness/caching of `strnlen` results across subregion writes, unknown calls, global invalidation, and indirect pointer escape. Uses optional builtin form through `BUILTIN`.
- Dependencies/integration: tied to CStringChecker metadata caching and invalidation of symbolic string-length facts.
- Risks/study notes: comments explain why these tests fail today: current conjured-value and metadata invalidation behavior is too weak/too strong in the wrong places. This file documents desired future behavior rather than enforced current behavior.
