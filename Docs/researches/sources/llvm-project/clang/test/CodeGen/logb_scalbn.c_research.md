# Research: sources/llvm-project/clang/test/CodeGen/logb_scalbn.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/logb_scalbn.c`
Purpose: end-to-end CodeGen test for `__builtin_logbf`, `__builtin_logb`, `__builtin_scalbnf`, and `__builtin_scalbn` on `amdgcn-amd-amdhsa` and `spirv64-amd-amdhsa`, under default/ignore/strict/maytrap FP exception modes plus `-fmath-errno`. Important symbols are the small wrappers like `test_logbf_var`, `test_scalbnf_var3`, etc., and the checked lowering points `@llvm.frexp.*`, `@llvm.fabs.*`, `@llvm.ldexp.*`, or fallback libcalls `logbf/logb/scalbnf/scalbn` when errno semantics are required. Integration role: it locks in Clang’s choice between intrinsic expansion and libcall emission, including target-specific address spaces (`addrspace(5)` for AMDGCN stack, `addrspace(4)` for SPIR-V functions). Risks/study notes: the checks are dense and highly ABI-sensitive, so backend calling-convention or address-space changes can cause broad churn; the file is most useful for understanding how `-fmath-errno` blocks builtin folding while FP-exception mode does not here.
