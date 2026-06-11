# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi.c`
- Purpose: broad ABI conformance test for Clang’s SystemZ C lowering, covering scalar returns/args, complex numbers, aggregates, float-like aggregates, transparent unions, and `__builtin_va_arg` expansion.
- Important symbols/config: `RUN:` matrix exercises `s390x-linux-gnu` across multiple CPUs, `+vector`, and both hard/soft float ABIs; `CHECK`, `HARD-FLOAT`, and `SOFT-FLOAT` prefixes distinguish calling convention expectations. Representative probes include `pass_*`, `va_*`, and many tiny structs/unions sized to trigger register vs indirect passing.
- Dependencies/integration: depends on `clang_cc1` emitting LLVM IR and `FileCheck` matching ABI details like `signext`, `sret`, `dead_on_return`, register save area offsets, and `__va_list_tag` field usage. It is effectively an executable spec for SystemZ ABI lowering in Clang CodeGen.
- Risks/study notes: very sensitive to ABI attribute spelling and IR canonicalization; many tests assert exact byte offsets for varargs (`reg_count`, overflow area, FPR vs GPR handling), so backend/frontend refactors can cause churn. The float-like aggregate block is especially important because alignment and hard/soft-float mode change whether a single-member struct is lowered as FP, integer, or indirect.
