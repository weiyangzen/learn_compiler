# Research: sources/llvm-project/clang/test/CoverageMapping/coroutine.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/coroutine.cpp`
- Purpose: Tests coverage mapping for coroutine control flow, including `co_return`, `co_await`, and `co_yield`.
- Important symbols/config: minimal coroutine support types, `f1(int)` and `f2(int)`; checks branches/gaps across coroutine expressions.
- Dependencies/integration/risk: Coroutines rewrite control flow heavily; coverage must track source, not transformed state machine structure.
