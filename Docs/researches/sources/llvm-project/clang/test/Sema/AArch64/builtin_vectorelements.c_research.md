# Research: sources/llvm-project/clang/test/Sema/AArch64/builtin_vectorelements.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/AArch64/builtin_vectorelements.c`
Purpose: validates `__builtin_vectorelements(svuint8_t)` against SVE and SME target/calling-mode combinations. Key configuration is on `target("sve")`, `target("sve2p1")`, `target("sme")`, `target("sme2p1")`, plus `__arm_streaming` and `__arm_streaming_compatible`. Role: this ties sizeless SVE type legality to target features and streaming state; the main risk is diagnostic wording churn because the same builtin is used to exercise multiple legality paths.
