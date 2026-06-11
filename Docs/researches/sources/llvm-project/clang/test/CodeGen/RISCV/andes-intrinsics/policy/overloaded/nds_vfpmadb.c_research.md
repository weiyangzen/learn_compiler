# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfpmadb.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfpmadb.c`
Purpose: overloaded counterpart to the packed-fp half-precision fused operation tests, covering `__riscv_nds_vfpmadb_*` lowering to `llvm.riscv.nds.vfpmadb*`. It uses `+xandesvpackfph`, spans fp16 LMULs `mf4`..`m8`, scalar fp32 operand `op2`, all policy families, and explicit-rounding overloads. Important symbols are overloaded APIs without the long type suffixes, observed implicit/external rounding immediates (`7` vs `0`), and masked policy immediates (`2/0/1`). Integration role: checks that overloaded Andes packed-fp APIs resolve identically to the non-overloaded surface while exercising the shorter public API. Risks/study notes: because the overload set mixes optional rounding arguments and policy variants, these tests are valuable for catching ambiguity or wrong builtin selection rather than wrong IR typing.
