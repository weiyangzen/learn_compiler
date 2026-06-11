# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter1/toy.cpp

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter1/toy.cpp`
Single-file Kaleidoscope REPL that spans lexing, AST, recursive-descent parsing, LLVM IR generation, and ORC JIT execution. Important globals are `BinopPrecedence`, `NamedValues`, `FunctionProtos`, `TheModule`/`TheContext`/`Builder`, and `TheJIT`; notable AST/codegen types include `IfExprAST`, `ForExprAST`, `VarExprAST`, `PrototypeAST`, and `FunctionAST`. It depends directly on LLVM IR APIs plus `KaleidoscopeJIT.h`, and exposes `putchard`/`printd` as `extern "C"` host-callable helpers for JIT’d code. Integration role: tutorial baseline for mutable variables, user-defined unary/binary operators, top-level expression execution, and per-expression module lifetime via `ResourceTracker`. Risks/study notes: parser state is entirely global and stdin-driven; assignment handling uses unchecked `static_cast<VariableExprAST *>`; `NamedValues[Name]` inserts null entries on misses; verification happens but many failures are only stderr diagnostics.
