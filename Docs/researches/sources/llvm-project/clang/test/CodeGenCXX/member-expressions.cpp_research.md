# Research: sources/llvm-project/clang/test/CodeGenCXX/member-expressions.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-expressions.cpp`
Covers several member-expression corner cases: static member access through objects/temporaries (`PR5392`), enum member naming through object expressions, static member functions called from temporaries, and qualified base access in multiple inheritance (`c_ptr->B::foo`, `B::x`). Its integration role is ensuring codegen preserves semantic base adjustment and does not materialize unnecessary objects for static members; study focus is on how qualified base access introduces explicit GEP chains.
