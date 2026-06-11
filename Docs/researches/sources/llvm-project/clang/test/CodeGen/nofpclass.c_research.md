# Research: sources/llvm-project/clang/test/CodeGen/nofpclass.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/nofpclass.c`
Purpose: comprehensive regression suite for `nofpclass` parameter/return attributes and `nnan`/`ninf` fast-math flags under `-menable-no-nans` / `-menable-no-infs`, across scalar, vector, complex, matrix, direct/indirect/variadic calls, and OpenCL/C differences.  
Important symbols/configuration: many typedefs (`float2`, `double2`, `half2`, `dx5x5_t`), external decls, and representative functions such as `defined_func_f32`, `call_extern_func`, `defined_complex_func_*`, `call_variadic`, `call_m256d`, `call_matrix`; check prefixes `CFINITEONLY`, `NONANS`, `NOINFS`, `CLFINITEONLY`.  
Dependencies/integration: spans type system lowering, ABI coercions, libcall generation (`__muldc3`, `__mulsc3`), call-site attribute propagation, and fast-math flag selection.  
Risks/study notes: this is an ABI-and-IR-shape stress test; useful for studying how finite-only assumptions thread through every kind of signature and how OpenCL’s optimized IR differs from default C lowering.
