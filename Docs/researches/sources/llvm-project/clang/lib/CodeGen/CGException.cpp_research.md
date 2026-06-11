# Research: sources/llvm-project/clang/lib/CodeGen/CGException.cpp

Source group: `group-004877-d01e86a993a9`
Grouped report: `Docs/researches/groups/group-004877-d01e86a993a9_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGException.cpp`
Purpose: Clang CodeGen’s central exception-handling emitter for C++, ObjC, ObjC++, and Windows SEH. It selects EH personalities per target/runtime, builds landing pads / funclet dispatch, emits `throw` / `rethrow` / `try` / `catch` / exception-spec logic, and outlines SEH helpers for `__except` / `__finally`.

Important symbols and configuration:
- Runtime entrypoint builders: `getFreeExceptionFn`, `getUnexpectedFn`, `getSehTryBeginFn`, `getSehTryEndFn`, `CodeGenModule::getTerminateFn`, `getCatchallRethrowFn`.
- Personality selection: `EHPersonality` constants plus `getCPersonality`, `getObjCPersonality`, `getCXXPersonality`, `getObjCXXPersonality`, `getSEHPersonalityMSVC`, and `EHPersonality::get(...)`.
- ObjC++ optimization: `CodeGenModule::SimplifyPersonality()` rewrites ObjC++ personality uses to plain C++ if all landing pads are C++-only.
- Throw / exception object setup: `EmitAnyExprToExn`, `EmitCXXThrowExpr`, `FreeException` cleanup, exception/selector slots via `getExceptionSlot`, `getEHSelectorSlot`.
- Exception specifications: `EmitStartEHSpec`, `EmitEndEHSpec`, `emitFilterDispatchBlock`; behavior varies for MS ABI, Wasm EH, Emscripten/no-EH, `noexcept`, `throw()`, and pre-C++17 dynamic specs.
- Try/catch lowering: `EnterCXXTryStmt`, `ExitCXXTryStmt`, `popCatchScope`, `emitCatchDispatchBlock`, `emitCatchPadBlock`, `emitWasmCatchPadBlock`.
- Landing-pad / unwind core: `getInvokeDestImpl`, `EmitLandingPad`, `getEHDispatchBlock`, `getFuncletEHDispatchBlock`, `getEHResumeBlock`, `getTerminateLandingPad`, `getTerminateHandler`, `getTerminateFunclet`.
- Finally support for zero-cost EH: `FinallyInfo::enter/exit`, `PerformFinally`, `CallEndCatchForFinally`.
- Windows SEH path: `EmitSEHTryStmt`, `EnterSEHTryStmt`, `ExitSEHTryStmt`, `EmitSEHLeaveStmt`, `VolatilizeTryBlocks`, `PerformSEHFinally`, `CaptureFinder`, `EmitCapturedLocals`, `recoverAddrOfEscapedLocal`, `startOutlinedSEHHelper`, `GenerateSEHFilterFunction`, `GenerateSEHFinallyFunction`, `EmitSEHExceptionCodeSave`.

Dependencies:
- Clang CodeGen subsystems: `CGCXXABI`, `CGCleanup`, `CGObjCRuntime`, `CodeGenFunction`, `CodeGenModule`, `ConstantEmitter`, `CGDebugInfo`.
- AST/runtime metadata: `FunctionDecl`, `CapturedDecl`, `CXXTryStmt`, `CXXCatchStmt`, `SEHTryStmt`, `SEHExceptStmt`, `SEHFinallyStmt`, `ObjCAtThrowStmt`, `MangleContext`, RTTI descriptors.
- LLVM IR/EH primitives: `landingpad`, `resume`, `catchswitch`, `catchpad`, `catchret`, cleanup pads, and intrinsics such as `eh_typeid_for`, `wasm_get_exception`, `wasm_get_ehselector`, `wasm_rethrow`, `localaddress`, `localrecover`, `eh_recoverfp`, `eh_exceptioncode`.

Integration role:
- Sits at the ABI boundary between Clang AST semantics and LLVM EH IR.
- Delegates ABI-specific operations (`emitThrow`, `emitRethrow`, `emitBeginCatch`, terminate emission, catch type info) to `CGCXXABI`.
- Delegates ObjC throw/type behavior to `CGObjCRuntime`.
- Populates function personality functions and unwind edges so later LLVM backend / EH preparation passes can lower to target-specific tables and helper code.

Risks and edge cases:
- Many target/runtime forks: Itanium, MSVC, GNUstep, GCC ObjC, Wasm, z/OS, AIX, SEH, SJLJ, DWARF. Small regressions can be target-specific and hard to notice.
- Several explicit TODO / incomplete areas: MS ABI exception-spec handling, Wasm/Emscripten dynamic exception specs, funclet-model filter support (`llvm_unreachable` in `getFuncletEHDispatchBlock` for filters).
- Semantics caveat called out in `EmitAnyExprToExn`: final copy-ctor during throw is not fully modeled for terminate-on-throw behavior.
- GPU/OpenMP target and CUDA device paths intentionally disable real EH, emitting traps or treating `try` as plain blocks.
- SEH outlined helper capture recovery is subtle, especially nested outlining / frame recovery / x86 vs x64 calling conventions.
- `VolatilizeTryBlocks` mutates loads/stores/memintrinsics to volatile for async SEH (`-EHa`), which is correctness-sensitive and optimization-hostile by design.

Study notes:
- Read this file in layers: personality selection, slot management, landing-pad/dispatch construction, then language-specific frontends (`CXX`, ObjC++, SEH, Wasm).
- The key abstraction is `EHStack`: scopes (`Catch`, `Cleanup`, `Filter`, `Terminate`) determine dispatch blocks, landing pads, and cleanup emission.
- For MSVC/Wasm funclet EH, compare the code paths using `catchswitch`/`catchpad` against the classic Itanium `landingpad` path.
- For SEH, focus on how Clang outlines filters/finally blocks into internal helper functions and reconstructs parent-frame locals using `llvm.localrecover`.
