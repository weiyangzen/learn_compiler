# Research: sources/llvm-project/clang/lib/CodeGen/CodeGenFunction.h

Source group: `group-004888-c4305376d228`
Grouped report: `Docs/researches/groups/group-004888-c4305376d228_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CodeGenFunction.h`

- Purpose: declares `clang::CodeGen::CodeGenFunction`, the central per-function state and API surface for lowering Clang AST statements/expressions/declarations into LLVM IR. It owns control-flow construction, cleanups/EH, temporaries, ABI-sensitive argument/return handling, sanitizers, debug info, profiling, OpenMP/OpenACC/coroutines/ObjC/C++ emission, and target builtin lowering.

- Important symbols/configuration:
  - `TypeEvaluationKind` selects scalar / complex / aggregate lowering paths.
  - `DominatingLLVMValue`, `DominatingValue<Address>`, `DominatingValue<RValue>` implement conditional-cleanup value saving/restoration when IR values do not dominate all cleanup exits.
  - `CodeGenFunction::JumpDest` abstracts branch targets with EH cleanup depth, so non-local branches can thread through cleanup code.
  - State fields such as `CGM`, `Builder`, `EHStack`, `LocalDeclMap`, `ReturnBlock`, `ReturnValue`, `CurFn`, `CurFnInfo`, `CurGD`, `SanOpts`, `PGO`, `DebugInfo`, `LargestVectorWidth`, `ShouldEmitLifetimeMarkers` show that this class is both IR builder context and function-lifetime registry.
  - Extensive RAII helpers (`RunCleanupsScope`, `LexicalScope`, `OMPPrivateScope`, `OpaqueValueMapping`, `CGFPOptionsRAII`, `CGAtomicOptionsRAII`, `SanitizerScope`, etc.) are a major design pattern: almost every temporary mode/scope change is bracketed by stack objects.
  - Feature toggles flow from `LangOptions`, `CodeGenOptions`, sanitizer state, ARC exception mode, OpenMP/OpenACC/SYCL constructs, target info, and ABI hooks.

- Dependencies:
  - Internal CodeGen headers: `CGBuilder`, `CGLoopInfo`, `CGValue`, `CodeGenModule`, `EHScopeStack`, `SanitizerHandler`, `VarBypassDetector`.
  - Clang AST/front-end types for every major language feature: C++, ObjC, OpenMP, OpenACC, SYCL, coroutines, attributes, captured statements.
  - LLVM IR and utilities: `BasicBlock`, `Function`, `Instructions`, `OperandBundleDef`, `CanonicalLoopInfo`, profiling metadata, sanitizer stats, constrained FP enums, OpenMP IR builder.
  - Tight coupling to target-specific lowering via `TargetCodeGenInfo`, pointer authentication, builtin families (`AArch64`, `ARM`, `SVE`, `SME`, `X86`, `RISCV`, `AMDGPU`, etc.).

- Integration role:
  - This header is effectively the master interface for all function-level CodeGen implementation files. Most `CGExpr*`, `CGStmt*`, `CGDecl*`, `CGCXX*`, `CGObjC*`, `CGOpenMP*`, and target builtin emitters hang off this class.
  - `CodeGenModule` provides module/global context; `CodeGenFunction` specializes that into the active function, wiring AST traversal to LLVM IR emission.
  - The declaration surface shows cross-cutting integration points: debug stepping atoms, profile counter updates, cleanup stack manipulation, sanitizer checks, ABI argument expansion, outlined helper generation, and runtime call emission.

- Risks / complexity hotspots:
  - Exception/cleanup correctness is a primary risk: `EHStack`, deferred deactivation, lifetime-extended cleanups, funclets, SEH, ObjC EH, coroutine suspension, and conditional evaluation all interact.
  - `LocalDeclMap` remapping for OpenMP/captured regions/private scopes is subtle; stale or prematurely restored mappings would misaddress locals.
  - Address-space and pointer-auth helpers (`CreateTempAlloca`, `MaybeCastStackAddressSpace`, `EmitPointerAuth*`) are ABI/target sensitive and easy to misuse.
  - The class is extremely broad; invariant drift is possible because unrelated features share mutable state (`CurCoro`, `OutermostConditional`, `CXXThisValue`, `MustTailCall`, `SwitchInsn`, etc.).
  - Many APIs assume exact insertion-point / dominance conditions. Helpers like `EnsureInsertPoint`, `EmitBlock`, and conditional-save logic are there because misuse can silently produce invalid IR.
  - OpenACC methods are currently explicit no-ops/TODOs; visible behavior is just structured-block emission or nothing, so feature completeness is intentionally partial.

- Study notes:
  - Read this as an index, not a standalone implementation. Group the methods by subsystem: cleanup/EH, declarations, statements, lvalues/rvalues, calls/ABI, C++, ObjC/ARC, OpenMP/OpenACC, sanitizers, target builtins.
  - The most important architectural idea is that expression/statement lowering is stateful and scope-driven; RAII objects protect invariants more than inheritance does.
  - `JumpDest`, `RunCleanupsScope`, `ConditionalEvaluation`, `OpaqueValueMapping`, and `OMPPrivateScope` are good anchor abstractions for understanding how front-end semantics survive into IR.
  - Inline definitions at the end (`DominatingLLVMValue::save/restore`) illustrate the intended pattern: save non-dominating instructions into allocas before conditional cleanups, then reload later.
  - Because this is a header-only view, many declarations point to implementation elsewhere; follow method families into corresponding `CG*.cpp` files when deeper behavior is needed.
