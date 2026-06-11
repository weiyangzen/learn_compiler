# Research: sources/llvm-project/clang/test/CodeGen/blockstret.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/blockstret.c`
Purpose: validates block flags/signatures for blocks that return large structs and therefore use structure-return conventions. `BigStruct_t`, global block `global`, local block in `foo`, and `usesStruct` together check `BLOCK_USE_STRET` plus `BLOCK_HAS_OBJC_TYPE`, with target-specific expectations for x86_64/i386 versus arm64. Integration role: protects block ABI flag selection for aggregate returns. Risk/study note: arm64 differs by not setting the global block’s stret flag the same way as older Darwin ABIs.
