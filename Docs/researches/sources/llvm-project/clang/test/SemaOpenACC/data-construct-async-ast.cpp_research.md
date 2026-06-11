# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-async-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-async-ast.cpp`
Purpose: AST coverage for `async` on `data`, `enter data`, and `exit data`, with PCH replay. `TemplUses` checks plain function-call integer expressions, dependent `T{}` construction, and bare `async`; instantiated output confirms unresolved constructs become functional casts. Integration role: pins AST representation of data-construct async expressions. Risk: depends on exact cast/unresolved-construct formatting in dumps.
