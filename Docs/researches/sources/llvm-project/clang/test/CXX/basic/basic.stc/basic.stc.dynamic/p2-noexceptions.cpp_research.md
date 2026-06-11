# Research: sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/p2-noexceptions.cpp

Source group: `group-005090-0fe4c5b0193b`
Grouped report: `Docs/researches/groups/group-005090-0fe4c5b0193b_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.stc/basic.stc.dynamic/p2-noexceptions.cpp`
- Purpose: declaration-only conformance check for global allocation/deallocation signatures when exceptions support is not being stressed.
- Key symbols: local `namespace std` with `bad_alloc`/`size_t`, global `operator new/new[]/delete/delete[]`, and polymorphic `foo`.
- Dependencies / role / risks: Multi-standard `expected-no-diagnostics`. Integration role is front-end acceptance of the canonical declarations.
