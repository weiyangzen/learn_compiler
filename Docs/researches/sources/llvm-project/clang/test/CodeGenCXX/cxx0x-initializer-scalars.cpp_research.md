# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-scalars.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-scalars.cpp`
Very small scalar/value-init file checking zero-initialization of `int i{}` and that `void{}` / `void()` emit nothing beyond the function shell. Key symbol is `GH116440::f`; this protects against unnecessary CodeGen for no-op scalar/value init.
