# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-array-recipes-int.cpp

Source group: `group-005087-33ad5874d035`
Grouped report: `Docs/researches/groups/group-005087-33ad5874d035_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-array-recipes-int.cpp`
Purpose: regression test for the trivial-element baseline. It verifies that OpenACC `private` recipes for scalar `int` arrays only allocate privatized storage and do not emit constructor/destructor logic, even for bounded multidimensional slices.

Important symbols/configuration: `do_things<int>(A, B)` instantiates 1D/2D/3D arrays and applies the same `#pragma acc parallel private(...)` patterns; checked recipes include `@privatization__ZTSA5_i`, `@privatization__ZTSA5_A5_i`, and `@privatization__ZTSA5_A5_A5_i`.

Dependencies/integration role: this is the control case for the OpenACC-to-CIR recipe generator. It validates that the lowering path recognizes trivially-initializable/trivially-destructible element types and emits only `cir.alloca` plus `acc.yield`, regardless of bound count.

Risks: any future policy change that zero-initializes or otherwise touches private trivial storage would invalidate these checks. The test is intentionally minimal, so it will not catch correctness bugs in dynamic bound math beyond presence/absence of loops.

Study notes: bounded-section recipes still record `Bcnt1/2/3` in the privatization symbol, but the body is intentionally empty apart from allocation; full-array recipes differ mainly in alignment (`4` for bounded allocas, `16` for full-array allocas in current output).
