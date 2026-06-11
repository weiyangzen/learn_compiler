# Research: sources/llvm-project/clang/test/CIR/CodeGen/invoke-attrs.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/invoke-attrs.cpp`
- Purpose: verifies that call-site attributes survive exception-capable lowering, especially through flattened `invoke`/`try_call` forms.
- Important symbols: `S::method`, `S::ref_return`, `S::ref_param`, test functions `test_this_ptr_attrs`, `test_ref_param_attrs`, `test_ref_return_attrs`.
- Dependencies/integration: checks plain CIR call attrs, flattened CIR `cir.try_call`, and LLVM/OGCG `invoke` attributes for `nonnull`, `noundef`, `align`, and `dereferenceable`.
- Risks/study notes: important for EH correctness because lost attrs on invoke sites can silently degrade optimization or violate ABI expectations.
