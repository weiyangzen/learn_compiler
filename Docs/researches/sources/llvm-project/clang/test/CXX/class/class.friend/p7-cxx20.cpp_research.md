# Research: sources/llvm-project/clang/test/CXX/class/class.friend/p7-cxx20.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/class/class.friend/p7-cxx20.cpp`
- Purpose: AST-dump regression for linkage and module ownership of inline friend functions declared inside classes, across no-modules, header units, textual includes, and named modules.
- Key symbols/config: `split-file` yields `no-modules.cpp`, `header-unit.h`, `header.h`, `module.cpp`; classes `X`, `Y`, `A`, `Z`, `Inline`, `Constexpr`, `Consteval`, `GlobalModule`.
- Dependencies / role / risks: Depends on AST dump structure and module support. ABI/tooling relevance is high because linkage/module ownership of friend-defined functions is encoded in AST.
