# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-struct-onevect.c

Source group: `group-005175-abaca153d32b`
Grouped report: `Docs/researches/groups/group-005175-abaca153d32b_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-struct-onevect.c`
Purpose: Minimal ABI test for a struct containing one 128-bit vector.

Important symbols/configuration: `typedef float v4sf __attribute__((vector_size (16)));`, `struct s { v4sf v; };`, function `foo`.

Dependencies: Vector type lowering.

Integration role: Verifies that the struct is passed/returned directly as `<4 x float> inreg returned`, not by pointer.

Risks: Small but ABI-critical for vector wrappers.

Study notes: This is the vector analogue of the single-float wrapper test.
