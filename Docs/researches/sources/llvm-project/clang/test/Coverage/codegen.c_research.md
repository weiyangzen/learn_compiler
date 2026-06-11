# Research: sources/llvm-project/clang/test/Coverage/codegen.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/Coverage/codegen.c`
- Purpose: Emits LLVM IR/bitcode/debug-info for the shared C feature corpus on 32-bit and 64-bit targets.
- Important symbols/config: multiple `-emit-llvm`/`-emit-llvm-bc` runs; includes `c-language-features.inc`.
- Dependencies/integration/risk: Thin harness over the include file. Risk lives in the included corpus; this file mainly broadens target/config coverage.
