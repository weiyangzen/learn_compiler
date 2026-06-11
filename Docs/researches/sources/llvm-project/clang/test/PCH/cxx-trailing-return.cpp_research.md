# Research: sources/llvm-project/clang/test/PCH/cxx-trailing-return.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-trailing-return.cpp`
Purpose: checks that trailing-return typedef forms survive PCH and still conflict correctly with incompatible redefinitions. Important symbols are `typedef auto f() -> int; typedef int g();` followed by bad `typedef void f; typedef void g;`. Dependencies/integration: function type serialization and typedef redefinition rules. Risk/study note: useful for distinguishing sugar from canonical type identity.
