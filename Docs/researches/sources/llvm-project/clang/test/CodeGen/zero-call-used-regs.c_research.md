# Research: sources/llvm-project/clang/test/CodeGen/zero-call-used-regs.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/zero-call-used-regs.c`
Exhaustive attribute-mapping test for `-fzero-call-used-regs` defaults versus per-function `__attribute__((zero_call_used_regs(...)))` overrides. Important symbols are the ten tiny functions and many check prefixes; integration role is CLI/source precedence for LLVM `"zero-call-used-regs"`, with low semantic complexity but high formatting brittleness.
