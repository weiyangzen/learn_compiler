# Research: sources/llvm-project/clang/test/ASTMerge/cxx-rewritten-binary-operator/Inputs/std-compare.h

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/cxx-rewritten-binary-operator/Inputs/std-compare.h`
Local miniature `<compare>` substitute defining `partial_ordering`, `weak_ordering`, `strong_ordering`, comparison friend operators, and conversions. It removes libc++ dependency while still generating the AST forms needed for rewritten-binary-operator tests; risk is that changes here alter many dependent synthesized operator nodes.
