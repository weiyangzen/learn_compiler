# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-device_type-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-device_type-ast.cpp`
- Purpose: AST regression for `device_type`/`dtype` on `loop`.
- Key symbols/config: `NormalUses` emits multiple architecture combinations, including `*` and multi-identifier lists; templated `TemplUses<T>` provides instantiation replay. FileCheck verifies only clause presence/order before the `ForStmt`.
- Integration/risk/study notes: This file is purely structural and complements the stricter clause-order Sema tests. It also confirms that multiple architectures are stored textually in the AST printer path.
