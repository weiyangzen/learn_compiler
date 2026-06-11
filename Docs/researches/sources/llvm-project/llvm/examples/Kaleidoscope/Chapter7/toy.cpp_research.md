# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter7/toy.cpp

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter7/toy.cpp`
- Purpose: extends the Chapter 6 REPL/JIT with mutable variables and `var/in` declarations. It switches variable representation from SSA values to stack slots plus optimization-driven promotion.
- Important symbols: new token `tok_var`; new AST `VarExprAST`; `VariableExprAST::getName()` for assignment handling; `CreateEntryBlockAlloca()`; `NamedValues` now maps to `AllocaInst*`; `BinaryExprAST::codegen()` special-cases `'='`; `InitializeModuleAndManagers()` adds `PromotePass()`.
- Dependencies/config: adds `llvm/Transforms/Utils/Mem2Reg.h`; keeps ORC JIT and modern pass managers. `main()` installs `'='` precedence at `2`, enabling assignment expressions in the parser.
- Integration role: demonstrates the standard LLVM frontend pattern for mutable source variables: emit allocas in the entry block, load/store in frontend IR, then rely on mem2reg and scalar passes to recover SSA form.
- Risks/study notes: assignment uses `static_cast<VariableExprAST *>(LHS.get())`; if the LHS is not actually a variable, the null check is not real protection and the pattern relies on frontend discipline. `VarExprAST::codegen()` restores old bindings by writing possibly null allocas back into `NamedValues` instead of erasing them. As in Chapter 6, operator lookup for non-builtin binaries still asserts on missing functions.
