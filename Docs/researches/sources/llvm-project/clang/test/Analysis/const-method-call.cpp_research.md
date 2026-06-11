# Research: sources/llvm-project/clang/test/Analysis/const-method-call.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/const-method-call.cpp`
Large regression suite for invalidation behavior after const member calls. Types `A`, `B`, `C`, `MutDerived`, `Outer`, `D1`-`DOuter`, `Outer2`, and `gh77378::callable` verify that const methods preserve ordinary fields but invalidate mutable members and pointee memory, including inherited and contained cases. Study note: several FIXME blocks pin known gaps, especially circular references and conservative evaluation inside the `gh77378` callable/lambda stack.
