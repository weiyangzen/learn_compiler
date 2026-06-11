# Research: sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx1y.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx1y.cpp`
C++14-focused constant-init regression for constexpr constructors with mutation, modified static temporaries, variable templates of const references, and self-referential/static temporary updates. Key symbols are global `b`, namespace `ModifyStaticTemporary::{a,b,c}`, variable-template refs, `z`, and `z2`; the risk is partial evaluation storing the post-mutation value where the runtime still needs the original temporary state.
