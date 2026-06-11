# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-bitwise-ops.c

Source group: `group-005145-c571804d9776`
Grouped report: `Docs/researches/groups/group-005145-c571804d9776_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-bitwise-ops.c`

- Purpose: fixed-length SVE regression tests for bitwise operators and bitwise negation.
- Important configuration: same 512-bit `arm_sve_vector_bits(N)` setup and fixed `vscale=4` test mode as the VLS arithmetic file.
- Important symbols: `and_*`, `or_*`, `xor_*`, `neg_*` over bool, signed, and unsigned fixed-length SVE types.
- Dependencies and lowering: integer vectors again use `llvm.vector.extract/insert`. `fixed_bool_t` is special: the test bitcasts `<vscale x 16 x i1>` masks to `<vscale x 2 x i8>`, performs byte-wise logic, then bitcasts back, documenting Clang’s mask ABI representation at this boundary.
- Integration role: ensures operator lowering is consistent for both data vectors and predicate/mask vectors under the fixed-length SVE extension.
- Risks/study notes: float typedefs are present but unused here. Coverage is operator-focused only: no scalar-mixed variants, no instruction selection checks, and bool behavior is validated through ABI packing/unpacking rather than source-visible semantics alone.
