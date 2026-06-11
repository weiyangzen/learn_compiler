# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-newpm-pipeline.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-newpm-pipeline.cpp`
- Purpose: checks new pass manager pipeline includes coroutine passes at `-O0` and optimized levels.
- Key items: `-fdebug-pass-manager`, checks for `CoroEarlyPass`, `CoroSplitPass`, `CoroElidePass` at `-O1`, and `CoroCleanupPass`; trivial coroutine `foo`.
- Role/risk/study: pass-order smoke test rather than IR-semantic test.
