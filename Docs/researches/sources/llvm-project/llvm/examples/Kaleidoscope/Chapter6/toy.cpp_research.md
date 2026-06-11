# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter6/toy.cpp

Source group: `group-006145-8ca04ff6ad64`
Grouped report: `Docs/researches/groups/group-006145-8ca04ff6ad64_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter6/toy.cpp`
- Purpose: full Chapter 6 Kaleidoscope REPL/JIT example. It lexes/parses a small expression language, builds an AST, lowers to LLVM IR, optimizes each function, JITs definitions with ORC, and immediately evaluates top-level expressions.
- Important symbols: `Token` adds control flow and user-defined operator support; AST nodes `IfExprAST`, `ForExprAST`, `PrototypeAST`, `FunctionAST`; parser helpers `ParseIfExpr`, `ParseForExpr`, `ParsePrototype`; codegen globals `TheContext`, `TheModule`, `Builder`, `NamedValues`, `FunctionProtos`, `TheJIT`, and pass manager state.
- Dependencies/config: depends on `../include/KaleidoscopeJIT.h`, ORC JIT, modern pass-manager APIs, and scalar optimization passes (`InstCombine`, `Reassociate`, `GVN`, `SimplifyCFG`). `InitializeModuleAndManagers()` wires module data layout from the JIT and configures instrumentation plus function passes.
- Integration role: acts as the first “control flow + JIT” teaching step. Definitions are added as `ThreadSafeModule`s to the JIT; top-level expressions become `__anon_expr`, are looked up, called as native `double (*)()`, then removed via `ResourceTracker`.
- Risks/study notes: variables are immutable here (`NamedValues` maps directly to `Value*` arguments/loop PHIs), so later chapters must change storage strategy for assignment. `PrototypeAST::codegen()` does no explicit redefinition checking. User-defined binary operators fall through to `assert(F && "binary operator not found!")`, so malformed state aborts instead of reporting a recoverable error.
