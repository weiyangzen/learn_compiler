# Research: sources/llvm-project/clang/test/PCH/no-escaping-block-tail-calls.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/no-escaping-block-tail-calls.h`
Header defines block type `BlockTy`, helper `S0`, and struct `S` whose `m()` creates a `__block S0 x` and passes a block to `func`. The critical symbol is `func(BlockTy __attribute__((noescape)))`, which supplies the optimization fact the companion test validates. Risk area is attribute loss during serialization.
