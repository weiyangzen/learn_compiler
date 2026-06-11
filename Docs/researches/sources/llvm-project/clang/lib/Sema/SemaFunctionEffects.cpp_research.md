# Research: sources/llvm-project/clang/lib/Sema/SemaFunctionEffects.cpp

Source group: `group-004971-e7b68709ef86`
Grouped report: `Docs/researches/groups/group-004971-e7b68709ef86_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaFunctionEffects.cpp`

Implements Clang Sema-side verification and inference for function effects, centered on checking whether function/block bodies obey declared effects and whether additional callee-propagated effects can be inferred. The file builds a small intra-TU call-analysis pass (`Analyzer::run`) over `Sema::DeclsWithEffectsToVerify`, traverses bodies with `FunctionBodyASTVisitor`, records violations, and emits warnings/notes once dependent callees have been analyzed.

Important symbols and flow:
- `ViolationID`, `ViolationSite`, `Violation`: diagnostic payload types. `ViolationSite` preserves context such as member initializers and default arguments so notes point at the right source.
- `CallableInfo`: normalizes `FunctionDecl`, `BlockDecl`, and indirect-call-ish `ValueDecl` cases; caches declared effects and classifies call shape (`Function`, `Virtual`, `Block`, `Unknown`) plus special handling for `operator new/delete`.
- `PendingFunctionAnalysis` vs `CompleteFunctionAnalysis`: two-phase state machine. Pending state tracks explicit-effect violations, inferred-effect first violations, and unresolved direct callees; complete state exposes `VerifiedEffects` plus first-failure reasons for later transitive notes.
- `Analyzer::followCall`: core propagation rule. Direct verifiable callees can be deferred for later inference; indirect/virtual/unverifiable calls diagnose immediately if required effects are missing.
- `FunctionBodyASTVisitor`: walks code and maps constructs to effect exclusions, including throws/catches, ObjC messaging, static locals, TLS access, constructors/destructors, `new`/`delete`, default args, and implicit destructor calls. It intentionally skips non-runtime constructs like requires-clauses, concept requirements, `decltype`, `typeid`, and nested lambda/block bodies.
- `getBuiltinFunctionEffects`: hardcoded builtin effect model; selected builtins are treated as allocating or blocking, while unknown builtins default to “safe”.
- `Sema::*` entry points at bottom integrate this pass with attribute conflict checking, declaration queueing, later TU analysis, and effect-diff policy for conversions, redeclarations, and overrides.

Dependencies and integration role:
- Heavy dependence on Clang AST/Sema types (`Decl`, `Stmt`, `FunctionDecl`, `BlockDecl`, `DynamicRecursiveASTVisitor`, `FunctionEffectsRef`, diagnostics IDs, `SemaInternal.h`).
- Uses `Sema::AllEffectsToVerify` and `Sema::DeclsWithEffectsToVerify` as the pass input/output contract with earlier semantic processing.
- Diagnostics are emitted through `Sema::Diag`, so this file is not a standalone analysis engine; it is the semantic enforcement layer for function-effect attributes and inferred effect behavior within a translation unit.

Risks and edge cases visible here:
- Builtin modeling is explicitly incomplete (`FIXME` list); unknown builtins are treated as effect-free, which can under-diagnose.
- Recursion detection is minimal (“just enough to break cycles”), so analysis is sound for termination of the pass but not exhaustive as a call-graph algorithm.
- Indirect calls rely on function-type annotations only; casts or erased types degrade to conservative diagnostics or loss of inference.
- Lambda/block/local-record bodies are skipped from outer-function traversal by design; correctness depends on those declarations being separately queued elsewhere.
- Conditional effects are only partially handled in conflict/diff logic; several comments note identity-based condition comparison and delayed conflict detection.
- Only direct callees participate in inference. Virtual dispatch and function pointers are deliberately non-verifiable here.

Study notes:
- The main mental model is “verify explicit effects now, infer additional safe effects transitively when callees are directly analyzable”.
- The pass is demand-driven over declarations, not a prebuilt call graph: pending analyses push callees onto a stack, then are finalized once callees become complete.
- Diagnostics distinguish top-level violations from explanatory transitive notes; reading `emitDiagnostics` is the fastest way to understand user-visible behavior.
- For future changes, the most sensitive seams are `getBuiltinFunctionEffects`, `Analyzer::followCall`, and the visitor overrides that decide which AST constructs count as runtime behavior.
