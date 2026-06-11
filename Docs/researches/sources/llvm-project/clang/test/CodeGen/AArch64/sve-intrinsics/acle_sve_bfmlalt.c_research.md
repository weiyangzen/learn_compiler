# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfmlalt.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfmlalt.c`
Purpose: Companion to `bfmlalb`, but for the “top half” BF16 multiply-accumulate intrinsic `@llvm.aarch64.sve.bfmlalt`.  
Important symbols/config: identical build matrix and helper macros; lane tests again use `0` and `7`, and `_n_` form checks BF16 scalar splatting into vector IR.  
Dependencies/integration: ties Clang ACLE parsing to the correct LLVM intrinsic family for top-half BF16 lane selection.  
Risks/study notes: because this mirrors `bfmlalb`, mismatches between the two files can reveal copy/paste or builtin-table skew; there is no negative testing for illegal lane values.
