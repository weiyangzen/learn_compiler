# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-soft-float.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-soft-float.c`
Purpose: Tests ppc64 soft-float ABI handling for scalar FP and homogeneous float aggregates.

Important symbols/configuration: `func_p1`–`func_p3` cover scalar FP. `func_f1`–`func_f9`, `func_fab`, `func_fabc`, `func_f2a2b` cover HFA-like structs under `-msoft-float -mfloat-abi soft`, with separate BE/LE expectations. `call_*` functions verify caller-side marshaling.

Dependencies: ABI lowering only; uses `llvm.memcpy` for nontrivial aggregate coercions.

Integration role: Ensures soft-float disables hardware-FP calling convention assumptions while still applying target aggregate packing rules.

Risks: Endianness meaningfully changes return strategy for small float aggregates. Caller-side memcpy/load patterns are sensitive to optimizer and ABI classification.

Study notes: LE can still return some small aggregates in integer registers; BE more often uses sret for the same shapes in this test suite.
