# Research: sources/llvm-project/clang/test/SemaOpenACC/routine-construct-ast.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/routine-construct-ast.cpp`
Large AST-dump regression for `#pragma acc routine`, including explicit targets (`routine(function)` / `routine(Lambda)`), declaration-attached forms, lambdas, generic lambdas, member functions, static members, nested-name specifiers, dependent members, `bind`, `nohost`, `device_type`/`dtype`, and execution-partition clauses (`seq`, `gang`, `worker`, `vector`). It verifies both `OpenACCRoutineDecl` standalone declarations and `OpenACCRoutineDeclAttr` attached to functions/lambda call operators, then checks template instantiation for dependent structs `DepS<T>` and `TemplFunc<T>`. Integration role is broad: this file locks down how routine directives attach to declarations and how clause payloads survive template substitution and PCH, with notable risk around lambda operator annotation and dependent name resolution.
