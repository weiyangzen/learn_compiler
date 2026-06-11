# Research: sources/llvm-project/clang/test/Analysis/unified-sources/source2.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/unified-sources/source2.cpp`
- `Purpose:` Second included source for unified-source diagnostics.
- `Key symbols/config:` `testNullDereference()` dereferences `x = 0`; `ContainerInCodeFile::method()` returns `0`, and `testContainerMethodInCodeFile()` should warn.
- `Dependencies/integration:` Contrasts with `source1.cpp` by defining the container class in the code file itself.
- `Risks/study notes:` This isolates the effect of source location on container-method inlining heuristics.
