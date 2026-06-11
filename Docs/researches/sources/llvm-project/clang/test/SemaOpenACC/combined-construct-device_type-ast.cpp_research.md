# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-device_type-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-device_type-ast.cpp`
Purpose: AST regression for combined OpenACC `parallel/serial/kernels loop` directives carrying `device_type` and `dtype` clauses. Important symbols/config: `RUN` lines use `%clang_cc1 -fopenacc -ast-dump` plus PCH round-trip; `PCH_HELPER`, `NormalUses`, templated `TemplUses`, and `Inst` verify both pattern and implicit instantiation ASTs. Dependencies/integration: relies on Clang OpenACC parsing, AST printing, template instantiation, and AST serialization preserving device-kind spellings like `default`, `nvidia`, `host`, `multicore`, `*`. Risks/study notes: `CHECK-NEXT` makes this brittle to AST shape/order changes; good reference for how combined-construct AST nodes store multiple device selectors and `dtype` synonyms.
