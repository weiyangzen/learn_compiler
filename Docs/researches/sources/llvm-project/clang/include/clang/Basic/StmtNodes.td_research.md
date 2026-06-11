# Research: sources/llvm-project/clang/include/clang/Basic/StmtNodes.td

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/StmtNodes.td`
- Purpose: TableGen node hierarchy for Clang statements/expressions and related AST subjects. It establishes inheritance, abstractness, and category structure for core statements, ObjC/C++/CUDA/OpenMP/OpenACC/HLSL constructs, and many expression kinds.
- Dependencies/integration/risk: includes `ASTNode.td` and likely feeds generated AST node enums, visitors, RTTI/support code, and attribute-subject wiring. Risk is schema centrality: incorrect base classes or abstract flags here propagate into generated AST infrastructure and can break traversal, casting, or codegen assumptions.
