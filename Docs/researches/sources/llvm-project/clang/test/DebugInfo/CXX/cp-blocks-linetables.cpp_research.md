# Research: sources/llvm-project/clang/test/DebugInfo/CXX/cp-blocks-linetables.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/cp-blocks-linetables.cpp`
Purpose: ensures line tables include block-cleanup calls like `_Block_object_dispose` in nested-block scenarios. Key symbols are the `__block` vars `x`/`y`, nested block literals, and `main`; dependency is `-fblocks`. Study note: cleanup edges need line attribution even when full variable/type DI is absent.
