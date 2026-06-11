# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/variadic.c

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/variadic.c`
- Purpose: Validates SPIR-V IR lowering of C varargs calls, including default promotions and aggregate/vector passing.
- Important symbols/config: `varargs_simple`, `varargs_complex`, local structs, `int4`; checks `alloca`, integer/float promotions, `byval` for aggregates, vector passing, and memcpy from constant address space.
- Dependencies/integration/risk: This is ABI-sensitive CodeGen coverage. Study the contrast between promoted scalars and preserved aggregate/vector forms; risk is backend/frontend disagreement on vararg lowering details.
