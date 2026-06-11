# Research: sources/llvm-project/clang/test/SemaCXX/ms-friend-lookup.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-friend-lookup.cpp`
- `Purpose / integration`: Tests Microsoft extension behavior for unqualified friend declarations naming enclosing-scope entities, including fix-it hints.
- `Key points`: Cases cover TU-scope, enclosing namespace scope, qualified and unqualified fixes, function friends that MSVC treats differently, and injection of friend forward declarations into surrounding scopes. The important output is the warning plus suggested qualification fix-it.
