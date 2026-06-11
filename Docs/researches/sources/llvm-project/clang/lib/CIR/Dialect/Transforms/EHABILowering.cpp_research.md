# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/EHABILowering.cpp

Source group: `group-004868-6ae7eaa3046e`
Grouped report: `Docs/researches/groups/group-004868-6ae7eaa3046e_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/EHABILowering.cpp`
- Purpose: lowers flattened, ABI-agnostic CIR exception-handling ops into ABI-specific EH form. Current implementation supports only Itanium C++ ABI; MSVC path is explicitly rejected.
- Important symbols: abstract `EHABILowering`; concrete `ItaniumEHLowering`; `EhTokenMap` mapping `!cir.eh_token` to `(exception_ptr, type_id)` pairs; runtime declaration helpers `ensureRuntimeDecls`, `ensureClangCallTerminate`; per-op lowering via `lowerEhInitiate`, `lowerDispatch`, `lowerConstructCatchParam`, and `lowerInitCatchParam`.
- Itanium lowering model: `cir.eh.initiate` becomes `cir.eh.inflight_exception`; dispatch becomes `cir.eh.typeid` plus compare/branch chain; catch begin/end become `__cxa_begin_catch`/`__cxa_end_catch`; terminate becomes `__clang_call_terminate`; resume becomes `cir.resume.flat`; EH tokens are erased in favor of explicit ptr/u32 block arguments.
- Dependencies/integration: depends on module triple (`cir.triple`) to choose ABI; creates or reuses runtime decls like `__gxx_personality_v0`, `__cxa_*`, `_ZSt9terminatev`; assumes flattened EH CFG/token graph already exists and walks from `cir.eh.initiate` roots through branches/users.
- Catch parameter details: supports reference and non-trivial-copy construction in `lowerConstructCatchParam`; `resolveCatchCopyThunk` finds verifier-marked thunk functions and inlines single-block bodies; throwing calls cloned from the thunk are converted to terminate-on-throw `try_call`s.
- Risks: many assumptions are enforced by asserts or NYI errors: no Microsoft ABI, no multi-block catch-copy thunks, limited `InitCatchKind` support, hardcoded unwind header size for reference catches, and strong expectations about thunk shape and token graph structure. Shared dispatches are handled carefully via deferred erasure.
- Study notes: this pass assumes prior CFG flattening and later LLVM lowering. The main mental model is “replace abstract EH token flow with explicit landing-pad data flow plus Itanium runtime calls.”
