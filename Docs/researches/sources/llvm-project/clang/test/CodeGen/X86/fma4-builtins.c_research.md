# Research: sources/llvm-project/clang/test/CodeGen/X86/fma4-builtins.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/fma4-builtins.c`
Covers AMD FMA4 builtins (`macc/msub/nmacc/nmsub` and addsub variants) for 128-bit and 256-bit vectors, again with constexpr result validation through `builtin_test_helpers.h`. Key lowering patterns are generic `llvm.fma.*` for most forms and `llvm.x86.fma.vfmaddsub.*` for alternating add/sub, with scalar forms explicitly rebuilt from extracted low elements.

Its integration role is preserving legacy FMA4 header semantics in both IR generation and constant folding, which matters because FMA4 is distinct from Intel FMA despite overlapping math intent. Risk is ecosystem rarity: ISA support is legacy and this file mainly guards frontend mapping/canonicalization rather than widely used backend paths.
