# Research: sources/llvm-project/clang/test/CodeGen/inline-asm-mrv.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-asm-mrv.c`
Purpose: regression for multi-result-value inline asm avoiding unnecessary allocas under optimization. `sad16_sse2` has one asm with multiple tied `+r` operands and another returning `ret` through `"=r"`. Dependency is optimized LLVM IR generation with a grep assertion that no `alloca` remains. Integration role: protects register-only lowering for inline asm outputs and tied operands. Risk: tuple/result destructuring regressions could silently reintroduce stack temporaries.
