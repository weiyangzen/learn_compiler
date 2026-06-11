# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-vget.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-vget.c`
- Purpose: Checks that `vget_low` and `vget_high` intrinsics compile to single `shufflevector` operations without unnecessary bitcasts.
- Important symbols/config: Broad type coverage across signed/unsigned integers, polynomial types, and `float32x4_t`; comment explicitly states the no-bitcast goal.
- Dependencies: `<arm_neon.h>`; LLVM `shufflevector` only.
- Integration role: Protects a clean IR shape for half-vector extraction, which matters for optimization quality and readability of generated IR.
- Risks: The test validates structure rather than final machine code. It covers extraction only, not reinsertion or concatenation operations.
- Study notes: This is one of the cleanest files in the set: the expected lowering is purely lane slicing, and the checks document the exact shuffle masks for low vs high halves.
