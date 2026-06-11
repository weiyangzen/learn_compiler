# Research: sources/llvm-project/clang/test/OpenMP/target_defaultmap_codegen_02.cpp

Source group: `group-005921-146bd242c290`
Grouped report: `Docs/researches/groups/group-005921-146bd242c290_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_defaultmap_codegen_02.cpp`
- Purpose: focused codegen coverage for `defaultmap(present: ...)`, added on top of earlier defaultmap behavior. It verifies that implicit mappings gain the `OMP_MAP_PRESENT` bit for scalar, aggregate, pointer, and complex-scalar cases.
- Important configuration: `CK1`..`CK4`; 32-bit and 64-bit target triples; PCH replay; `-fopenmp-simd` negative checks ensure no target runtime lowering when only SIMD mode is enabled.
- Important symbols/checks: `[[TYPES]]` constants use `4640`, representing target-param + implicit + present. Each block still checks `__tgt_target_kernel` argument marshaling and outlined kernel parameter shape.
- Dependencies: same harness pattern as the first file, but narrower in scope; depends on Clang recognizing `present` only for supported OpenMP versions and emitting the correct map-type bit.
- Integration role: guards the incremental extension of defaultmap semantics without revalidating the entire matrix from `_01.cpp`.
- Risks/study notes: because `present` is encoded as a flag layered onto existing mapping kinds, regressions can look like “mostly correct” codegen with only the map-type integer wrong. This file is useful when tracing version-gated defaultmap feature additions.
