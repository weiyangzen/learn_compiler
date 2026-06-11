# Research: sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/defs.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/submodules-merge-defs/defs.h`
Purpose: dense merge-stress header for Clang modules, covering classes, nested types, friends, typedef-tags, enums, templates, partial/explicit specializations, alias templates, and inline definitions. Key symbols: `A`, `B`, `D::X`, `F`, `H/I/J`, `MemberClassTemplate::A`, multiple namespaces. Dependencies: standalone. Role: canonical “same declarations seen through different submodules” input. Risks/study notes: several declarations are intentionally tricky or malformed-looking to test lookup, access checking, disambiguation, redecl merging, and specialization identity rather than runtime behavior.
