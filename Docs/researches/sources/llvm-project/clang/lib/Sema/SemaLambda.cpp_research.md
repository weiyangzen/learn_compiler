# Research: sources/llvm-project/clang/lib/Sema/SemaLambda.cpp

Source group: `group-004973-c7e9ccb02eed`
Grouped report: `Docs/researches/groups/group-004973-c7e9ccb02eed_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaLambda.cpp`
Purpose: Clang Sema implementation for C++ lambda semantics. This file builds lambda closure types, call operators, captures, conversion operators, numbering/mangling state, return-type deduction, and instantiation support for nested/generic lambdas.

Important symbols and behavior:
- `getStackIndexOfNearestEnclosingCaptureReadyLambda` and `clang::getStackIndexOfNearestEnclosingCaptureCapableLambda` implement the two-stage search for enclosing lambdas that may legally capture a variable or `this`, distinguishing “ready” from actually “capable” via `tryCaptureVariable` / `CheckCXXThisCapture`.
- `createLambdaClosureType`, `CreateLambdaCallOperator`, `CompleteLambdaCallOperator`, `handleLambdaNumbering` are the core closure/call-operator construction pipeline. `handleLambdaNumbering` ties lambdas to `MangleNumberingContext`, including forced numbering for CUDA/HIP/SYCL and special handling for inline/template/module-purview contexts.
- `getCurrentMangleNumberContext` is ABI-sensitive logic for deciding when lambdas require stable mangling across TUs, especially default arguments, data members, inline/template variables, concepts, and externally visible module entities.
- `getLambdaType`, `getDummyLambdaType`, `buildTypeForLambdaCallOperator`, `buildLambdaScopeReturnType`, `deduceClosureReturnType` implement lambda declarator parsing and result-type handling, including dependent/generic lambdas, C++14 auto deduction, and a non-C++ enum-return compatibility path for blocks.
- Init-capture support is split across `buildLambdaInitCaptureInitialization`, `createLambdaInitCaptureVarDecl`, `addInitCapture`; these synthesize `VarDecl`s for captures, deduce `auto` / `auto&`, analyze initialization, and preserve pack-expansion information.
- `ActOnLambdaExpressionAfterIntroducer`, `ActOnLambdaClosureQualifiers`, `ActOnLambdaClosureParameters`, `ActOnStartOfLambdaDefinition`, `ActOnLambdaExpr`, `BuildLambdaExpr`, `ActOnLambdaError` form the top-level parser/Sema lifecycle from introducer through body finalization or recovery.
- Conversion support: `addFunctionPointerConversion(s)` emits implicit conversion operators for captureless lambdas, including MSVC-specific calling-convention fanout; `addBlockPointerConversion` adds ObjC block conversion; `BuildBlockForLambdaConversion` constructs block literals for lambda-to-block conversion.
- `DiagnoseInvalidExplicitObjectParameterInLambda` enforces the C++2b explicit object parameter rule for lambdas, including derivation/access checks and cached cast paths in `Context.LambdaCastPaths`.
- `BuildCaptureInit`, `BuildCaptureField`, `CaptureHasSideEffects`, `DiagnoseUnusedLambdaCapture`, `ConstructFixItRangeForUnusedCapture` cover capture materialization, closure fields, warnings, and safe fix-it generation.
- Instantiation path: `getPatternFunctionDecl`, `addInstantiatedCapturesToScope`, and `LambdaScopeForCallOperatorInstantiationRAII` reconstruct scope state for generic/nested lambda instantiations, with a workaround for deferred body-instantiation gaps.

Dependencies and integration:
- Deeply coupled to `clang::Sema`, `LambdaScopeInfo`, `CapturingScopeInfo`, AST decl/expr types, template machinery, initialization analysis, diagnostics, and target/language options.
- Integrates with CUDA, SYCL, OpenMP, ARM SME checks, module mangling policy, constant-expression analysis, and block semantics.
- The file is both language-rules enforcement and ABI plumbing: capture legality and emitted closure identity are handled together.

Risks and tricky areas:
- Capture propagation across dependent nested lambdas is subtle; the “capture-ready” vs “capture-capable” split exists to avoid speculative or illegal outer captures.
- Mangling/numbering rules are easy to regress because they depend on ABI, template dependence, inline/module visibility, and device compilation modes.
- `addFunctionPointerConversion` reuses call-operator parameters in `TypeLoc` structures to preserve trailing-return-type references; this is intentionally delicate and noted with FIXME comments.
- `BuildLambdaExpr` delays some diagnostics and shadowing handling until the full capture list is known; reordering logic here can affect warning quality and AST correctness.
- `addInstantiatedCapturesToScope` explicitly documents a workaround for missing deferred lambda body instantiation, so template/capture bugs may cluster here.

Study notes:
- Read this as a state machine over `LambdaScopeInfo`: introducer parsing populates scope info, definition building attaches AST nodes, finalization converts scope captures into closure fields and `LambdaExpr`.
- For debugging capture bugs, trace `tryCaptureVariable` / `CheckCXXThisCapture` calls and the transition from `sema::Capture` to `LambdaCapture` plus `FieldDecl`.
- For ABI issues, focus on `getCurrentMangleNumberContext` and `handleLambdaNumbering`; for generic lambda instantiation issues, focus on `LambdaScopeForCallOperatorInstantiationRAII`.
