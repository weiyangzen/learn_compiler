# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenException.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenException.cpp`
Purpose: exception personality selection plus C++ throw/try/catch emission into CIR exception ops and cleanup machinery.

- Important symbols: `EHPersonality` static instances and `get(...)` selectors, `emitCXXThrowExpr`, `emitAnyExprToExn`, `addCatchHandlerAttr`, `emitBeginCatch`, `emitCXXTryStmt`, `isCatchOrCleanupRequired`.
- Personality selection is target/runtime-option driven: MSVC, DWARF, SJLJ, SEH, Wasm, ObjC, ObjC++ all map to specific personality names here.
- Catch setup: `callBeginCatch` creates `cir::BeginCatchOp` and pushes `CallEndCatch`; `initCatchParam` allocates the catch variable and emits either `cir::ConstructCatchParamOp` and/or `cir::InitCatchParamOp` depending on reference/scalar/aggregate/trivial/nontrivial-copy cases.
- Nontrivial catch-copy support: `getOrCreateCopyThunk` synthesizes a `linkonce_odr hidden` helper thunk keyed by canonical catch type mangling, then reuses normal aggregate emission inside that thunk.
- Try lowering: `emitCXXTryStmt` wraps the try block in `cir::TryOp`, builds handler regions with type attrs (`CatchAllAttr`, `UnwindAttr`, RTTI attrs), emits catch bodies, and relies on `RunCleanupsScope` for handler cleanup sequencing.
- Dependencies: `CIRGenCXXABI` for throw/rethrow and catch-handler RTTI, `EHScopeStack`, `CIRGenCleanup` concepts, target/language/codegen options, CIR exception ops.
- Risks: multiple NYI paths remain for ObjC throw objects, sanitizer-sensitive catch construction, async EH, function-try-block implicit rethrow handling, and some GPU/OpenMP cases. Correctness also depends on ABI hooks not shown here.
- Study notes: read personality selection separately from try/catch lowering. The most nontrivial CIR-specific part is catch-parameter construction via `ConstructCatchParamOp` plus optional synthesized copy thunk.
