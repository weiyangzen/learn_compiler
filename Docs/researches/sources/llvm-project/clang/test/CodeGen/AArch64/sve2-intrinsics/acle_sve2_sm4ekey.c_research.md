# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sm4ekey.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sm4ekey.c`
- Purpose: Companion test for SM4 key schedule intrinsic `svsm4ekey_u32`.
- Important symbols/config: Same harness pattern as `sm4e.c`; checks lowering to `llvm.aarch64.sve.sm4ekey`.
- Dependencies: `arm_sve.h`, `+sve-sm4`, LLVM SM4 intrinsic support, `FileCheck`.
- Integration role: Separately proves the frontend exposes both SM4 execution and key-expansion builtins.
- Risks: Coverage is intentionally tiny; it will not catch issues in combined crypto workflows or operand validation.
- Study notes: Good example of a focused builtin-to-intrinsic smoke test with no polymorphism.
