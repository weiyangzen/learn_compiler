# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter9/toy.cpp

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter9/toy.cpp`
- Purpose: adds source locations, AST dumping, and DWARF debug metadata generation on top of the mutable-variable frontend. It emits annotated IR rather than executing code.
- Important symbols: `SourceLocation`, `CurLoc`, `LexLoc`, and `advance()` track line/column; `DebugInfo` plus global `KSDbgInfo` manage `DICompileUnit`, cached double type, lexical scopes, and `emitLocation`; `DBuilder` builds metadata; `PrototypeAST` now stores `Line`; AST `dump()` methods expose parse structure.
- Dependencies/config: uses `DIBuilder`, `DILocation`, `DISubprogram`, and module flags for `"Debug Info Version"` plus Darwin-specific `"Dwarf Version"`. `main()` builds a compile unit for synthetic file `fib.ks`, finalizes debug info, and prints the module.
- Integration role: demonstrates how a frontend threads lexical source positions from the lexer into AST nodes, then into LLVM IR debug locations and local variable metadata.
- Risks/study notes: `ForExprAST::dump()` unconditionally dereferences `Step`, and `VarExprAST::dump()` unconditionally dereferences each initializer, so AST dumping can crash for omitted step/initializer cases. `FunctionAST::codegen()` moves `Proto` into `FunctionProtos` but later uses `Proto->getOperatorName()` on the error path; that is a moved-from/null dereference bug. `ParseForExpr()`/`ParseVarExpr()` do not pass explicit source locations into their AST constructors, so loop/var debug locations depend on the parser’s current token at construction time rather than the keyword location.
