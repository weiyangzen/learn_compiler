# Research: sources/llvm-project/clang/test/Modules/Inputs/using-decl-b.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/using-decl-b.h`
Purpose: extends `UsingDecl`, includes `using-decl-a.h`, and creates many global `using` declarations with potential hidden conflicts across functions, vars, and structs. Role: stress test for using-decl merging and hidden-name diagnostics. Risk: conflict patterns are deliberate, not reusable API.
