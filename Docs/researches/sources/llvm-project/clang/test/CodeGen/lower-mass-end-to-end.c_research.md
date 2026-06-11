# Research: sources/llvm-project/clang/test/CodeGen/lower-mass-end-to-end.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/lower-mass-end-to-end.c`
Purpose: validates PowerPC lowering to MASS library entry points when `-enable-ppc-gen-scalar-mass` is enabled together with either `-fapprox-func` or `-Ofast`. Important symbols are wrappers like `sin_f64`, `exp_f32`, and the expected callee names such as `__xl_sin`, `__xl_sin_finite`, `__xl_powf`, etc.; negative runs ensure ordinary libcalls remain when the flag or math mode is disabled. Integration role: this is an end-to-end target-library substitution test spanning Clang options, LLVM backend lowering, and target ABI differences for Linux and AIX. Risk: exact callee naming is vendor-library specific, so this file is coupled to PPC MASS conventions.
