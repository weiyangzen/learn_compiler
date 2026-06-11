# Research: sources/llvm-project/clang/test/DebugInfo/CXX/class-optzns.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/class-optzns.cpp`
Purpose: regression that available-externally vtables emitted for optimization do not force full class debug definitions. Key symbols are template `bar<int>`, dynamic class `foo`, and `_ZTV3foo = available_externally`. Study note: this is about keeping debug type emission tied to object-file ownership, not optimization artifacts.
