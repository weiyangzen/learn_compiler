# Research: sources/llvm-project/clang/test/CIR/CodeGen/variable-template-specialization.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/variable-template-specialization.cpp`
Purpose: verifies codegen for explicit variable template specializations and absence of codegen for partial specializations.

Important symbols/configuration: `template<int I> int var_template;`, explicit specializations for `<0>`, `<1>`, and `<2>` (the last as `some_struct`), plus partial specialization declarations named `partial_var_template_specialization_shouldnt_hit_codegen`. CIR checks globals `_Z12var_templateILi0EE`, `_Z12var_templateILi1EE`, `_Z12var_templateILi2EE`.

Dependencies/integration: target is `nvptx64-unknown-unknown`, but the file is mostly about template instantiation/codegen selection, not PTX-specific ABI. LLVM/OGCG both emit only the explicit specializations as globals.

Risks/study notes: the `-NOT` checks are the main regression guard. This file is valuable when debugging whether declaration-only or partial-specialization entities are being spuriously emitted.
