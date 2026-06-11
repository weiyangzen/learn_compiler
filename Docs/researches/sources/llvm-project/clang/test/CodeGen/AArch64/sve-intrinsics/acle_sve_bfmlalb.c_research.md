# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfmlalb.c

Source group: `group-005123-5a57d913b326`
Grouped report: `Docs/researches/groups/group-005123-5a57d913b326_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_bfmlalb.c`
Purpose: Regression test for BF16 multiply-accumulate “low half” intrinsics lowering to `@llvm.aarch64.sve.bfmlalb` and lane variants.  
Important symbols/config: same `+sve +bf16` and optional SME streaming setup as other BF16 files; covers base, lane `0/7`, and `_n_` scalar-broadcast forms.  
Dependencies/integration: validates frontend mapping from `svbfmlalb*` ACLE names to LLVM BF16 MLA intrinsics and constant-lane encoding.  
Risks/study notes: only `f32` accumulation is visible; as with sibling BF16 tests, this is mostly a precise CodeGen contract rather than a semantic test.
