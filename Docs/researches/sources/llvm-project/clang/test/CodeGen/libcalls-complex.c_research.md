# Research: sources/llvm-project/clang/test/CodeGen/libcalls-complex.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/libcalls-complex.c`
Purpose: checks whether `creal*`/`cimag*` calls are preserved or folded to direct IR extraction depending on builtin availability. Functions `test_creal`, `test_creall`, `test_crealf`, `test_cimag`, `test_cimagl`, `test_cimagf` distinguish `-fno-builtin`/per-builtin disables from default behavior. Dependencies are complex-number CodeGen on i386. Integration role: protects builtin simplification policy for complex accessors. Risk: ABI differences around complex representation make these simplifications target-sensitive.
