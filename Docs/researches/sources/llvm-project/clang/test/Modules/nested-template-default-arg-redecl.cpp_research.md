# Research: sources/llvm-project/clang/test/Modules/nested-template-default-arg-redecl.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/nested-template-default-arg-redecl.cpp`
Purpose/role: checks redeclaration merging for nested templates with default arguments. Important symbols/configuration: includes `alias2.h`, `var2.h`, `strct2.h`, `func2.h`, then takes addresses/uses of `var_outer::var<>`, `func_outer::func<>`, `strct_outer::strct<>`, `alias_outer::alias<>`. Dependencies/integration: `%S/Inputs/nested-template-default-arg-redecl` with local submodule visibility. Risks/study notes: default-argument redecls on nested templates are easy to duplicate or conflict during merge.
