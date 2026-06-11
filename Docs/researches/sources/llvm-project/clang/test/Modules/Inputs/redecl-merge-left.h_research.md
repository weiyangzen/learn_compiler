# Research: sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-left.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/redecl-merge-left.h`
Large left-side redeclaration fixture: repeated class/protocol/struct forward decls, ObjC `B`, typedefs `T1/T2`, functions/vars, explicit submodule entities, `DeclaredThenLoaded`, and `eventually_noreturn2`. Role is one half of redeclaration merge matrix. Risk/study: duplicated/partial declarations are deliberate.
