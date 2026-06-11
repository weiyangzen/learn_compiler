# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-intexpr-clause-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-intexpr-clause-ast.cpp`
Purpose: AST dump coverage for integer-expression clauses on compute constructs, replayed through PCH. `NormalUses` and `TemplUses` cover `num_workers`, `vector_length`, `num_gangs`, `async`, and rich `wait` forms (`queues`, `devnum`), with dependent and instantiated conversions from functions, enums, constructors, and user-defined conversions. Integration role: proves these clause expressions are represented precisely in AST, including optional/null fields on `async`/`wait`. Risk: one of the most brittle AST tests because it depends on exact cast layering and wait-clause internal layout.
