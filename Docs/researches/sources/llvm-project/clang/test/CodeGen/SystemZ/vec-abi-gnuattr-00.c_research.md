# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-00.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-00.c`
- Purpose: establishes that externally visible vector ABI use emits the `s390x-visible-vector-ABI` LLVM module flag and corresponding GNU attribute.
- Important symbols/config: `typedef ... v4i32`, external `bar(v4i32)`, local `foo()`. `MODFLAG` expects module flag value `1`; `ARCH10-ASM` vs `ARCH13-ASM` expect `.gnu_attribute 8, 1` and `8, 2`.
- Dependencies/integration: ties semantic vector exposure to both LLVM IR metadata and final assembly attributes, across CPU levels.
- Risks/study notes: this is the baseline for the subsequent `vec-abi-gnuattr-*` matrix. The asm attribute value varies by target CPU even though the module flag value here does not.
