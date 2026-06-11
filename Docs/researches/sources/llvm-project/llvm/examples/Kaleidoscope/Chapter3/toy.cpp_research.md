# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter3/toy.cpp

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter3/toy.cpp`
Adds LLVM IR generation to the Chapter 2 language. Key codegen symbols are `TheContext`, `TheModule`, `Builder`, `NamedValues`, plus `ExprAST::codegen`, `PrototypeAST::codegen`, and `FunctionAST::codegen`; top-level anonymous expressions are emitted and then erased after printing. Dependencies are core LLVM IR classes and verifier support only. Integration role: first end-to-end lowering path from parsed AST to valid `double`-typed LLVM functions, with extern support and operator lowering for `+`, `-`, `*`, `<`. Risks/study notes: variables map directly to argument `Value*`s, so there is no mutability or stack allocation yet; function redefinition is guarded only by checking `empty()` on existing IR bodies.
