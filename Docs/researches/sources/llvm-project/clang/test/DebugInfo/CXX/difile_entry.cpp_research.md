# Research: sources/llvm-project/clang/test/DebugInfo/CXX/difile_entry.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/difile_entry.cpp`
Purpose: regression that `DIFile` uses canonical filename/directory splitting when the path is under the compilation directory. Key symbols are `static int i = x();`, `__cxx_global_var_init`, and `_GLOBAL__sub_I_difile_entry.cpp`. Study note: it is about stable file identity in debug metadata.
