# Research: sources/llvm-project/clang/test/CodeGenCXX/unknown-anytype.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/unknown-anytype.cpp`
This file exercises the Clang-specific `__unknown_anytype` extension for variables and functions, including varargs, casts, member functions, `extern "C"`, sret returns, and function-pointer reinterpretation. `test0`-`test11` confirm CodeGen picks a concrete call/load ABI from the contextual cast without crashing. Risk is ABI ambiguity: the extension relies on contextual type recovery at each use site.
