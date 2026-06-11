# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmtOpenACC.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenStmtOpenACC.cpp`
- Purpose: lowers OpenACC directive AST nodes into MLIR OpenACC ops and regions, including compute/data constructs, wait/cache, and atomic forms.
- Important symbols:
  - `emitOpenACCOpAssociatedStmt` and `emitOpenACCOpCombinedConstruct` are generic helpers for region-bearing directives.
  - `emitOpenACCComputeConstruct`, `emitOpenACCDataConstruct`, `emitOpenACCCombinedConstruct`, `emitOpenACCLoopConstruct` callers select specific ops/terminators.
  - `emitOpenACCWaitConstruct` materializes devnum/queue operands with explicit integer casts.
  - `emitOpenACCCacheConstruct` appends `acc.cache` operands onto the currently active loop if one exists.
  - Atomic helpers `emitAtomicRead`, `emitAtomicWrite`, `emitAtomicUpdate`; `emitOpenACCAtomicConstruct` assembles read/write/update/capture forms.
- Dependencies: `CIRGenBuilder`, `CIRGenFunction`, Clang OpenACC AST clauses/statements, MLIR OpenACC dialect, generic stmt emission.
- Integration role: directive-level lowering layer from Clang OpenACC AST into region-based MLIR OpenACC operations.
- Risks:
  - `cache` outside an active `acc.loop` becomes a silent no-op by design.
  - Atomic update lowering uses a temporary alloca plus AST statement re-emission inside the update region; correctness depends on decl remapping around `X`.
  - Combined constructs rely on later clause emission to wire compute and loop pieces consistently.
- Study notes: the file is split between generic directive helpers and the more bespoke atomic lowering. The atomic-capture path is the most specialized code here.
