# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter5/toy.cpp

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter5/toy.cpp`
Extends the Chapter4 JIT’d language with `if/then/else` and `for/in`. New AST/codegen types are `IfExprAST` and `ForExprAST`; `IfExprAST::codegen` builds `then`/`else`/`ifcont` blocks with a `PHINode`, while `ForExprAST::codegen` models the induction variable as SSA with a loop-header PHI instead of mutable allocas. Dependencies stay aligned with Chapter4’s ORC + pass-manager stack. Integration role: demonstrates structured control-flow lowering and shows how SSA form can express loop-carried state cleanly. Risks/study notes: loop termination uses “non-zero means true” floating-point comparisons, which is simple but language-specific; `NamedValues` shadowing is manually restored and easy to break if later features add nested mutation.
