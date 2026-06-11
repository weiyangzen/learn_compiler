# Research: sources/llvm-project/clang/test/CodeGenCXX/vla-lambda-capturing.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vla-lambda-capturing.cpp`
This file checks lambda capture lowering when captured entities include VLA bounds and VLA storage addresses, including nested lambdas and PCH replay. `g`, template `f`, and template `b` verify the synthesized closure layouts, captured size fields, saved buffer pointers, and stack save/restore around `__typeof(buffer)`/`sizeof` use. Risk is that VLA capture needs both runtime extent values and backing storage pointers, not just ordinary references.
