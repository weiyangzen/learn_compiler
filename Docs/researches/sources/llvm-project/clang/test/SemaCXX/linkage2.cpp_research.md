# Research: sources/llvm-project/clang/test/SemaCXX/linkage2.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/linkage2.cpp`
- `Purpose / integration`: More linkage redeclaration coverage, focused on internal linkage, templates, overloadable functions, typedef-for-linkage timing, and local/internal types used as template arguments.
- `Key points`: `test1` rejects redeclarations with mismatched language linkage for externally-linked names; later namespaces explore friend declarations, internal-linkage exceptions, overloadable functions, template linkage merging, and delayed typedef naming (`typedef_name_for_linkage::F`). Risk is subtle divergence between entity linkage and function-type linkage, especially across standards modes.
