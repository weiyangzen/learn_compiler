# Research: sources/llvm-project/clang/lib/Analysis/ThreadSafetyCommon.cpp

Source group: `group-004849-7157018aa67b`
Grouped report: `Docs/researches/groups/group-004849-7157018aa67b_research.md`

## `sources/llvm-project/clang/lib/Analysis/ThreadSafetyCommon.cpp`
Purpose: translates Clang AST/CFG constructs into thread-safety TIL (`til::SExpr`) and builds an SCFG used by the thread-safety analysis pipeline.

Important symbols/configuration:
- `getSourceLiteralString` stringifies a narrow set of literals for diagnostics and falls back to `"#lit"` for unsupported literal kinds.
- `classifyCapability(TypeDecl|QualType)` extracts `CapabilityAttr` / `ReentrantCapabilityAttr`, defaulting to `{ "mutex", false }`.
- `SExprBuilder::translateAttrExpr` is the core attribute-expression translator. It builds a `CallingContext`, substitutes `this` / arguments, handles negation (`!`) and the special `"*"` wildcard lock expression.
- `SExprBuilder::translate*` methods cover AST lowering for refs, member access, calls, unary/binary ops, casts, array subscripts, conditional expressions, declarations, and GNU stmt-exprs. Unsupported constructs become `til::Undefined`.
- Local SSA-ish state is tracked with `LVarIdxMap`, `CurrentLVarMap`, `addVarDecl`, `updateVarDecl`, and Phi helpers (`makePhiNodeVar`, `mergeEntryMap`, `mergePhiNodesBackEdge`).
- CFG construction hooks (`enterCFG`, `enterCFGBlock`, `handlePredecessor`, `exitCFGBlockBody`, etc.) populate `til::BasicBlock`, instructions, arguments, and terminators.

Dependencies:
- Heavy dependence on Clang AST node classes, `CFG`, thread-safety attrs, and TIL node classes from `ThreadSafetyTIL.h`.
- Uses `llvm::scope_exit` for recursion-guard cleanup and LLVM string helpers for literal formatting.

Integration role:
- This is the bridge from parsed C/C++/ObjC code plus thread-safety attributes into the intermediate representation consumed by later lock/capability reasoning.
- It also canonicalizes some high-level constructs for the analysis, such as smart-pointer `.get()`, `operator*`, and `operator->` in `CapabilityExprMode`.

Risks:
- Several explicit approximations: unsupported expressions yield `til::Undefined`; nontrivial locals are mostly ignored in `translateDeclStmt`; smart-pointer handling is heuristic.
- `getFirstVirtualDecl` notes multiple inheritance is not handled correctly.
- `translateDeclRefExpr` contains a FIXME for implicit field references in C / attribute contexts, using synthetic projection on `SelfArg`.
- Back-edge Phi handling is conservative and later simplified; correctness depends on `simplifyIncompleteArg`.
- Literal capability expressions like `nullptr`/`0` are silently rejected as nonsense.

Study notes:
- Read `translateAttrExpr`, `translateDeclRefExpr`, and the CFG enter/exit methods first; they explain most of the representation choices.
- The local-variable alias resolution path (`LookupLocalVarExpr`, `VarsBeingTranslated`) is important for stable capability identity.
- The file mixes AST lowering and CFG SSA construction; understanding `addStatement` plus Phi creation is key.
