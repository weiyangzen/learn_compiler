# Research: sources/llvm-project/clang/test/DebugInfo/CXX/callsite-edges.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/callsite-edges.cpp`
Purpose: covers call-site debug-info edge cases: undefined virtual declarations, pure virtuals, and nested-class virtual methods. Key symbols are `CEmpty`, `CBase`, `CD0::CD1`, and functions `edge_a/b/c`. Study note: useful for understanding when declaration-only `DISubprogram`s are enough to annotate indirect call targets.
