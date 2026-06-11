# Research: sources/llvm-project/clang/test/AST/ast-dump-comment-json.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-comment-json.cpp`
Purpose: exhaustive JSON-dump coverage for parsed documentation comments. It exercises plain text, empty comments, block commands, param/tparam commands, inline commands, HTML tags, verbatim blocks, and variadic parameter docs, with generated checks that pin nested comment-node JSON. Integration is the comment parser plus JSON dumper; risk is extreme brittleness from fixed source offsets and detailed tree structure.
