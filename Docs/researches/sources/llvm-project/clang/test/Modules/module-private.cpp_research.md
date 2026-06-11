# Research: sources/llvm-project/clang/test/Modules/module-private.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/module-private.cpp`
Purpose/role: comprehensive test of `__module_private__` visibility rules and misuse diagnostics. Important symbols/configuration: imports `module_private_left` and `module_private_right`; hidden entities (`HiddenStruct`, `Integer`, `f1`, `vector`, `hidden_var`) must stay unavailable, while public `VisibleStruct` remains usable; later declarations test illegal private redeclarations, private specializations, private parameters/local vars/typedefs, and ABI sanity via `sizeof(VisibleStruct)`. Dependencies/integration: `%S/Inputs/module.modulemap` defines the imported modules. Risks/study notes: this is the main reference for semantic restrictions on module-private declarations.
