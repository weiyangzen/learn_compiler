# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmt.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmt.cpp`
- Purpose: central statement dispatcher for CIR generation, including generic control flow, labels/gotos, scopes, switch lowering, and routing to OpenACC/OpenMP emitters.
- Important symbols:
  - `emitStmt` is the main dispatch over `StmtClass`.
  - `emitSimpleStmt` handles simple/control transfer statements early.
  - `emitCompoundStmt`, `emitCompoundStmtWithoutScope`, `emitAttributedStmt` manage lexical/symbol scopes.
  - Control-flow builders: `emitIfStmt`, `emitForStmt`, `emitWhileStmt`, `emitDoStmt`, `emitSwitchStmt`, plus helpers for switch case normalization.
  - `emitReturnStmt` and `emitReturnOfRValue` lower return-slot semantics.
  - `terminateStructuredRegionBody` patches missing yields in region-based CIR constructs.
- Dependencies: `CIRGenBuilder`, `CIRGenFunction`, many Clang AST stmt classes, CIR ops, OpenACC/OpenMP stmt emitters.
- Integration role: this is the top-level AST statement lowering hub for the CIR backend.
- Risks:
  - Large switch tables mean coverage is broad but uneven; many stmt kinds still route to `errorNYI`.
  - Return lowering still uses store-to-alloca then reload; comments note this redundancy is expected for now.
  - Structured-region cleanup relies on later CFG flattening/canonicalization instead of classic IR branching-through-cleanups behavior.
- Study notes: for control flow, the pattern is usually `cir::ScopeOp` + builder lambda + `terminateStructuredRegionBody`. For OpenACC/OpenMP, this file mainly shows where those directive-specific emitters plug into generic stmt lowering.
