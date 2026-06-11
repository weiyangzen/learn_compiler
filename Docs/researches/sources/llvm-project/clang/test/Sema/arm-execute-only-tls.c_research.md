# Research: sources/llvm-project/clang/test/Sema/arm-execute-only-tls.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-execute-only-tls.c`
Target-feature restriction test for execute-only ARM. `_Thread_local int t;` is accepted normally but rejected with `+execute-only` because TLS lowering needs data relocations/constant pools. Study note: this is a policy test tying frontend acceptance to backend codegen feasibility.
