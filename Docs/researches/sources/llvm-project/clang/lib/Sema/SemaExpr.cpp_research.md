# Research: sources/llvm-project/clang/lib/Sema/SemaExpr.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaExpr.cpp`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaExpr.cpp/chunk-fc1672f65584-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaExpr.cpp/chunk-fc1672f65584-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaExpr.cpp/chunk-fc1672f65584-00003-of-00004_research.md` |
| 4 | 786432-889499 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaExpr.cpp/chunk-fc1672f65584-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fc1672f65584-00001-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaExpr.cpp`

This chunk implements a large portion of Clang semantic analysis for expressions: declaration use checks, implicit conversions, literal construction, identifier lookup, generic selection, unary/type traits, array/matrix subscripting, default arguments/default member initializers, and function-call argument conversion.

Important symbols and responsibilities:

- `Sema::CanUseDecl`, `Sema::DiagnoseUseOfDecl`, `CheckDeclInExpr`: validate whether declarations can be referenced, including deleted functions, unavailable declarations, `auto` self-reference, constraints, CUDA/SYCL/OpenMP restrictions, Objective-C properties, weak references, and target TLS support.
- Conversion entry points:
  - `DefaultFunctionArrayConversion`
  - `DefaultLvalueConversion`
  - `DefaultFunctionArrayLvalueConversion`
  - `UsualUnaryConversions`
  - `DefaultArgumentPromotion`
  - `UsualArithmeticConversions`
- Arithmetic conversion helpers handle complex, floating, integer, fixed-point, overflow-behavior, enum, Unicode character, and unsupported `__float128`/`__ibm128` conversions.
- Literal handling:
  - `ActOnStringLiteral`
  - `ActOnUnevaluatedStringLiteral`
  - `ActOnCharacterConstant`
  - `ActOnNumericConstant`
  - `BuildFloatingLiteral`
  - User-defined literal lookup/building via `BuildCookedLiteralOperatorCall`, `BuildLiteralOperatorCall`, and `LookupLiteralOperator`.
- Name lookup and declaration reference construction:
  - `ActOnIdExpression`
  - `BuildDeclarationNameExpr`
  - `BuildDeclRefExpr`
  - `DiagnoseEmptyLookup`
  - `DiagnoseDependentMemberLookup`
  - `UseArgumentDependentLookup`
- Type-trait and unary trait support:
  - `CreateUnaryExprOrTypeTraitExpr`
  - `CheckUnaryExprOrTypeTraitOperand`
  - `CheckAlignOfExpr`
  - `CheckVecStepExpr`
  - Supports `sizeof`, `alignof`, `_Countof`, `vec_step`, vector element queries, pointer-auth type discriminators, and OpenMP SIMD alignment.
- Subscript handling:
  - `ActOnArraySubscriptExpr`
  - `CreateBuiltinArraySubscriptExpr`
  - `CreateBuiltinMatrixSubscriptExpr`
  - `CreateBuiltinMatrixSingleSubscriptExpr`
  - Supports C/C++ pointer/array semantics, Objective-C subscripting, MS property subscripts, matrix subscripts, vector subscripts, WebAssembly table rejection, and `noderef` diagnostics.
- Function-call/default initialization logic:
  - `ConvertArgumentsForCall`
  - `GatherArgumentsForCall`
  - `DefaultVariadicArgumentPromotion`
  - `BuildCXXDefaultArgExpr`
  - `BuildCXXDefaultInitExpr`
  - `CheckCXXDefaultArgExpr`
  - Includes default argument instantiation, immediate invocation rebuilding, parameter conversions, variadic promotions, static array argument warnings, and HLSL out/inout parameter handling.

Key dependencies visible in the chunk:

- Clang AST: `Expr`, `Decl`, `Type`, `ASTContext`, `DeclContext`, `CXXRecordDecl`, `StringLiteral`, `IntegerLiteral`, `CallExpr`, etc.
- Clang Sema subsystems: Objective-C, CUDA, SYCL, OpenMP, OpenACC, HLSL, ARM/SVE, overload resolution, initialization, templates, diagnostics.
- Lexer/parsing support: `StringLiteralParser`, `CharLiteralParser`, `NumericLiteralParser`, `Lexer`, `Token`.
- LLVM utilities: `APInt`, `APFloat`, UTF conversion helpers, `SmallVector`, `StringRef`, `SaveAndRestore`.

Integration role:

This file is a central semantic bridge between parsed expressions and typed Clang AST nodes. Parser callbacks enter here through `ActOn*` methods, and this code performs language-mode-specific validation, overload participation, implicit cast insertion, diagnostic emission, and AST construction. It also coordinates with target/language extensions such as CUDA/HIP, SYCL, OpenCL, HLSL, Objective-C ARC, OpenMP/OpenACC, WebAssembly, ARM SVE, pointer authentication, fixed point, `_BitInt`, and overflow-behavior types.

Risks and tricky areas:

- Conversion ordering is delicate. Many functions assume placeholders, array/function decay, lvalue-to-rvalue conversion, and promotions happen in specific sequences.
- Diagnostics are language-version-sensitive, often changing between C90/C99/C23/C2y and C++11/C++20/C++23/C++26.
- Several checks are target-specific; changing them can regress CUDA/SYCL/OpenCL/HLSL/WebAssembly/ARM behavior.
- Default argument and default member initializer rebuilding interacts with immediate functions, source-location expressions, lifetime extension, cleanups, and template instantiation.
- Subscript handling has many special cases: Objective-C pseudo-object subscripting, MS properties, matrices, vectors, VLAs, array decay, dependent expressions, and `noderef`.
- The chunk ends mid-definition in `isPlaceholderToRemoveAsArg`, so later placeholder/call-processing behavior is incomplete in this view.

Study notes:

- Start with `ActOnIdExpression`, `BuildDeclarationNameExpr`, and `BuildDeclRefExpr` to understand how names become expression nodes.
- Then trace `DefaultFunctionArrayLvalueConversion`, `UsualUnaryConversions`, and `UsualArithmeticConversions`; these are foundational for most operator checking.
- For call semantics, read `ConvertArgumentsForCall` together with `GatherArgumentsForCall` and `DefaultVariadicArgumentPromotion`.
- For literal behavior, `ActOnNumericConstant` is especially dense because it encodes suffix, target-width, fixed-point, floating, `_BitInt`, imaginary, and UDL rules.
- Treat diagnostics as part of the semantic contract; many branches exist primarily to preserve standard conformance warnings, compatibility diagnostics, or recovery behavior.

### Chunk 2: `chunk-fc1672f65584-00002-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaExpr.cpp`

This chunk is core Clang semantic analysis for expressions. It covers call expression construction, builtin handling, casts, compound/init-list expressions, conditional operators, assignment conversion constraints, vector/matrix conversions, and several binary operator checkers.

Important symbols and flows:

- `Sema::ActOnCallExpr`, `Sema::BuildCallExpr`, and `Sema::BuildResolvedCallExpr` are the main call-building path. They normalize paren-list callees, lower placeholders, handle pseudo-destructors, dependent calls, overload calls, member calls, CUDA kernel calls, direct builtin calls, argument conversion, return type validation, and immediate invocation checks.
- `rewriteBuiltinFunctionDecl` creates an overload-like builtin declaration when builtin pointer parameters need to inherit an argument address space. This is target/address-space sensitive and preserves CUDA host/device attributes before merging attributes.
- `checkDirectCallValidity` handles `enable_if`-style disabled direct calls without running on impossible arity.
- `tryImplicitlyCaptureThisIfImplicitMemberFunctionAccessWithDependentArgs` supports lambda `this` capture for dependent implicit member accesses.
- `DiagnosedUnqualifiedCallsToStdFunctions` warns on unqualified unary `move` / `forward` calls and suggests `std::`.
- `BuildCompoundLiteralExpr`, `ActOnInitList`, and `BuildInitList` implement C/C++ compound literal and initializer-list semantics, including VLA restrictions, constant initialization at file scope, address-space restrictions, C non-trivial union destruction checks, and cleanup tracking.
- `ActOnCastExpr`, `BuildVectorLiteral`, `PrepareScalarCast`, `CheckVectorCast`, `CheckExtVectorCast`, and matrix/vector helpers decide cast kinds and validate scalar, vector, matrix, SVE/RVV, AltiVec, OpenCL, and fixed-point conversions.
- `CheckConditionalOperands` handles C conditional operator semantics, delegating C++ to `CXXCheckConditionalOperands`. It includes OpenCL vector-condition handling, null pointer rules, ObjC pointer composition, block pointer compatibility, pointer/integer extension handling, void operand extensions, WebAssembly table rejection, and nullability merging via `computeConditionalNullability`.
- `CheckAssignmentConstraints` and `CheckSingleAssignmentConstraints` are central assignment compatibility routines. They classify scalar, pointer, block pointer, ObjC pointer, atomic, reference, vector, sampler, `nullptr_t`, transparent union, overflow-behavior type, and address-space conversions.
- Binary operator checkers visible here include `CheckVectorOperands`, `CheckSizelessVectorOperands`, `CheckMultiplyDivideOperands`, `CheckRemainderOperands`, `CheckAdditionOperands`, `CheckSubtractionOperands`, `CheckShiftOperands`, and the beginning of `CheckCompareOperands`.

Key dependencies and configuration:

- Heavy use of `ASTContext`, `QualType`, `ExprResult`, `FunctionDecl`, `FunctionProtoType`, `CastKind`, `AssignConvertType`, `LangOptions`, diagnostics, and target information.
- Language/target branches include C++, C23, CUDA, HIP, OpenMP, OpenCL, HLSL, ObjC/ARC, AltiVec, ZVector, WebAssembly, AArch64 SME/SVE, RVV, AMDGPU/SPIR-V, PPC, and pointer authentication.
- Subsystem hooks include `ObjC()`, `OpenMP()`, `CUDA`, `HIP`, `HLSL()`, `ARM()`, `AMDGPU()`, builtin metadata through `Context.BuiltinInfo`, and target data through `Context.getTargetInfo()`.

Integration role:

- This code is a semantic gate between parsed expressions and typed AST nodes. It inserts implicit casts, creates `CallExpr`, `CUDAKernelCallExpr`, `CompoundLiteralExpr`, `InitListExpr`, `ConditionalOperator`, and related AST nodes, while also producing language-mode-specific diagnostics.
- It centralizes many ABI-relevant decisions: vector and sizeless vector compatibility, function pointer conversions, interrupt/no-caller-saved-register call restrictions, address-space casts, pointer authentication compatibility, AArch64 SME function attribute compatibility, and CUDA/HIP builtin behavior.

Risks and study notes:

- Address-space handling appears in builtin rewriting, HIP builtin arguments, pointer conditionals, assignment, block pointers, and pointer arithmetic. Changes here can silently affect GPU/OpenCL/HIP correctness.
- Vector behavior is highly target- and language-sensitive. SVE/RVV ambiguity diagnostics explicitly mention ABI risk; lax vector conversions and AltiVec compatibility are especially fragile.
- `CheckAssignmentConstraints` is intentionally permissive for C/GCC compatibility but also classifies many warning-worthy cases. Treat return enum values as diagnostic policy, not just validity.
- Several paths mutate `ExprResult` by inserting casts. Callers must pass `ConvertRHS` / compound-assignment flags correctly or AST shape and diagnostics can diverge.
- Builtins with custom type checking bypass normal function type validation until `CheckBuiltinFunctionCall`; HLSL builtin aliases get explicit argument conversion before custom checking.
- Conditional and comparison diagnostics include many “quality of implementation” warnings: tautological comparisons, string literal comparisons, `NULL` arithmetic, precedence suggestions, ObjC literal comparison, sizeof division, and division by zero. These are interleaved with hard semantic checks, so ordering matters.

### Chunk 3: `chunk-fc1672f65584-00003-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaExpr.cpp`

- **Purpose:** This chunk is a dense semantic-analysis core for expressions. The visible code validates and rewrites built-in binary/unary operations, emits targeted diagnostics, computes result types, manages expression-evaluation contexts, and records language-semantic side effects such as odr-use, captures, immediate invocations, and cleanups.

- **Important symbols and behaviors:**
  - `CheckCompareOperands` handles pointer / `nullptr_t` / block pointer / Objective-C pointer / OpenCL special-type comparisons, including C++20 `<=>` result typing via `getComparisonCategoryForBuiltinCmp` and `CheckComparisonCategoryType`.
  - `GetSignedVectorType`, `GetSignedSizelessVectorType`, `CheckVectorCompareOperands`, `CheckSizelessVectorCompareOperands`, `CheckVectorLogicalOperands`, `CheckMatrixLogicalOperands`, `CheckMatrixElementwiseOperands`, `CheckMatrixMultiplyOperands` implement vector / sizeless vector / matrix operator semantics and result-type selection.
  - `diagnoseXorMisusedAsPow` is a syntax-aware warning pass for `2 ^ n` / `10 ^ n` likely intended as exponentiation, with fix-its and careful macro / literal-format suppression.
  - `CheckBitwiseOperands`, `CheckLogicalOperands`, `CheckCommaOperands`, `CheckIncrementDecrementOperand`, `CheckAddressOfOperand`, `CheckIndirectionOperand`, `CheckAssignmentOperands` form the main builtin operand-validation pipeline.
  - `CheckForModifiableLvalue`, `DiagnoseConstAssignment`, `DiagnoseRecursiveConstFields` drive rich diagnostics for non-modifiable lvalues, const fields, const-returning calls, readonly Objective-C messages, and capture-induced constness.
  - `CreateBuiltinBinOp` / `BuildBinOp` and `CreateBuiltinUnaryOp` / `BuildUnaryOp` are the central construction entry points, selecting builtin vs overloaded semantics, applying conversions, and building `BinaryOperator`, `CompoundAssignOperator`, and `UnaryOperator` AST nodes.
  - Builtin-expression constructors in view: `BuildBuiltinOffsetOf`, `BuildVAArgExpr`, `ActOnChooseExpr`, `ActOnGNUNullExpr`, `ActOnSourceLocExpr`, `ActOnEmbedExpr`, block / statement-expression builders, and `BuildCXXReflectExpr`.
  - Constant-evaluation machinery: `VerifyIntegerConstantExpression`, `CheckForImmediateInvocation`, `HandleImmediateInvocations`, `TransformToPotentiallyEvaluated`, `PushExpressionEvaluationContext`, `PopExpressionEvaluationContext`.
  - Reference / capture / odr-use tracking: `MarkFunctionReferenced`, `MarkVarDeclODRUsed`, `MarkCaptureUsedInEnclosingContext`, `isOdrUseContext`, `isVariableAlreadyCapturedInScopeInfo`, `isVariableCapturable`.

- **Configuration and language switches heavily exercised here:**
  - `LangOpts.CPlusPlus`, `CPlusPlus20`, `CPlusPlus23`, `C23`, `C99`
  - `OpenCL`, OpenCL version gates, address spaces, queue / clock-event special types
  - `ObjC`, `ObjCAutoRefCount`, ObjC block and pointer conversions
  - `HLSL` and HLSL 2021 logical-operator restrictions with fix-its
  - `AltiVec`, `ZVector`, SVE / sizeless vector support
  - `CUDA`, `OpenMP`, `PointerAuthCalls`, `RecoveryAST`, WebAssembly-specific restrictions

- **Dependencies visible in the chunk:**
  - Core AST / type services through `ASTContext`, `QualType`, `Expr`, `Decl`, `FunctionDecl`, `CXXMethodDecl`, `BlockDecl`, `RecordDecl`, `VectorType`, `MatrixType`.
  - Extensive collaboration with other Sema subsystems: `ObjC()`, `HLSL()`, `AMDGPU()`, `CUDA()`, `OpenMP()`, `PseudoObject()`.
  - Diagnostic plumbing is central: many branches exist purely to produce precise `diag::...` errors / warnings / fix-its rather than only accept / reject.
  - Lexer / source-manager usage appears in typo heuristics and fix-it generation (`Lexer::getSourceText`, token-end calculations, macro suppression).

- **Integration role:**
  - This code is on the hot path from parsed syntax to typed AST nodes for ordinary expressions.
  - It mediates between parser tokens (`ConvertTokenKindToBinaryOpcode`, `ConvertTokenKindToUnaryOpcode`), overload resolution, target / language-mode rules, and later AST consumers.
  - It also seeds downstream semantics by recording cleanups, potential dereferences, volatile-assignment warnings, immediate-invocation candidates, undefined-but-used entities, deferred instantiations, and block captures.

- **Risks / sensitive areas in the visible code:**
  - Very high branch complexity: many language-mode and target-specific forks can easily regress each other.
  - Diagnostics are tightly interleaved with conversions; changing control flow can alter both AST shape and emitted warning/error quality.
  - `CheckBitwiseOperands` contains a duplicated `isSveVLSBuiltinType()` block in this chunk; that is worth checking in full-file context to confirm whether intentional or redundant.
  - Immediate-invocation handling and evaluation-context popping mutate stored expression state; subtle ordering bugs here could affect constexpr / consteval diagnostics or duplicate suppression.
  - Address-of / dereference handling mixes standard rules, extensions, and ABI quirks, especially around member pointers, temporaries, WebAssembly, OpenCL captures, and pointer-authenticated virtual methods.
  - Block / lambda capture and odr-use marking are semantically delicate: they affect instantiation timing, diagnostics, emitted definitions, and host/device legality.

- **Study notes:**
  - Read this chunk as layered pipelines:
    1. operand normalization / conversions,
    2. language-mode legality checks,
    3. diagnostics and fix-its,
    4. AST node construction,
    5. side-effect bookkeeping.
  - The best anchor functions for understanding flow are `BuildBinOp`, `CreateBuiltinBinOp`, `BuildUnaryOp`, `CreateBuiltinUnaryOp`, `CheckAssignmentOperands`, and `PopExpressionEvaluationContext`.
  - Many “simple” warnings are implemented with source-sensitive heuristics (`xor` vs exponentiation, precedence warnings, self-assignment, logical-vs-bitwise confusion); these are as important as type rules for user-facing behavior.
  - Because this is a partial chunk, some helpers referenced here are defined elsewhere; the visible code still shows that this file acts as the semantic dispatcher and diagnostic hub for expression handling.

### Chunk 4: `chunk-fc1672f65584-00004-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaExpr.cpp`

This chunk covers semantic analysis for variable capture, declaration reference marking, ODR-use tracking, condition checking, placeholder expression resolution, and `__unknown_anytype` rebuilding in Clang Sema.

**Purpose**

The visible code handles how expressions interact with surrounding semantic contexts:

- Capturing variables into lambdas, blocks, and captured regions.
- Deciding when a variable reference is an ODR-use versus a non-ODR-use.
- Marking variables, bindings, functions, members, and template arguments as referenced.
- Checking boolean and switch-like conditions.
- Diagnosing assignment-in-condition and extra-parenthesized equality typos.
- Rewriting expressions involving Clang placeholder types such as overload sets, bound members, pseudo-objects, builtin functions, matrix incomplete indexes, OpenMP array sections, and `__unknown_anytype`.

**Important Symbols**

- `Sema::tryCaptureVariable`: central capture algorithm. It walks outward through `FunctionScopes`, checks whether capture is needed/permitted, then walks back inward adding captures.
- `captureInBlock`, `captureInCapturedRegion`, `captureInLambda`: implement capture-type and by-ref/by-copy rules for the three capture contexts.
- `isVariableCapturable`: visible tail enforces restrictions such as flexible array members, `__block` in lambdas/captured statements, OpenCL block restrictions, and structured binding capture rules.
- `buildLambdaCaptureFixit`: produces fix-its for explicit/default lambda captures when implicit capture is unavailable.
- `rebuildPotentialResultsAsNonOdrUsed`: mini tree-transform that rewrites potential results as non-ODR-use expressions after lvalue-to-rvalue or discarded-value analysis.
- `Sema::CheckLValueToRValueConversionOperand`, `ActOnConstantExpression`, `CleanupVarDeclMarking`: manage delayed ODR-use decisions.
- `DoMarkVarDeclReferenced`, `DoMarkBindingDeclReferenced`, `MarkExprReferenced`: core reference-marking pipeline.
- `FixDependencyOfIdExpressionsInLambdaWithDependentObjectParameter`: marks lambda-captured id expressions type-dependent when dependent explicit object parameters affect copied captures.
- `EvaluatedExprMarker`, `MarkReferencedDecls`: AST visitors for marking referenced declarations in expressions/types.
- `Sema::DiagRuntimeBehavior`, `DiagIfReachable`: suppress or defer runtime diagnostics depending on evaluation context and reachability.
- `Sema::CheckCallReturnType`: rejects calls returning incomplete types unless delayed for `decltype`.
- `DiagnoseAssignmentAsCondition`, `DiagnoseEqualityWithExtraParens`, `CheckBooleanCondition`, `ActOnCondition`: statement-condition validation and diagnostics.
- `RebuildUnknownAnyFunction`, `RebuildUnknownAnyExpr`: rebuild debugger-oriented `__unknown_anytype` expressions into concrete function/object/call types.
- `Sema::CheckPlaceholderExpr`: dispatches placeholder expression handling.

**Dependencies and Configuration**

This code is tightly integrated with Clang AST and Sema infrastructure:

- AST node types: `DeclRefExpr`, `MemberExpr`, `CallExpr`, `ObjCMessageExpr`, `LambdaExpr`, `RecoveryExpr`, `ImplicitCastExpr`, `FunctionParmPackExpr`, `GenericSelectionExpr`, `ChooseExpr`.
- Declaration types: `VarDecl`, `ParmVarDecl`, `BindingDecl`, `FunctionDecl`, `CXXMethodDecl`, `FieldDecl`, `ObjCMethodDecl`.
- Type system: `QualType`, `ReferenceType`, `PointerType`, `FunctionType`, `FunctionProtoType`, `BlockPointerType`, placeholder `BuiltinType`s.
- Scope state: `FunctionScopes`, `CapturingScopeInfo`, `LambdaScopeInfo`, `BlockScopeInfo`, `CapturedRegionScopeInfo`.
- Language options influence behavior heavily: C++, C++17/20, CUDA, OpenCL, OpenMP, OpenACC, HLSL, ARC, WebAssembly target checks, RecoveryAST.
- Diagnostics are routed through `Diag` with many `diag::*` IDs and sometimes `FixItHint`.

**Integration Role**

This chunk sits on the semantic path for nearly every expression reference. It decides whether a name reference:

- merely marks a declaration as referenced,
- triggers template instantiation,
- requires lambda/block/OpenMP capture,
- becomes an ODR-use,
- can be rewritten as a non-ODR-use,
- is valid in the current language/evaluation context,
- or should become a recovery expression after diagnostics.

It also connects Sema expression checking with OpenMP/OpenACC validation, CUDA lambda behavior, constant evaluation, template instantiation queues, Objective-C ARC, and target-specific type restrictions.

**Risks**

- `tryCaptureVariable` is performance-sensitive by comment: it runs for every `DeclRef` formation. The early bailout on `CapturingFunctionScopes == 0` is important.
- Capture logic has many language-specific exceptions; changes risk regressions across lambdas, blocks, OpenMP target/private captures, structured bindings, VLAs, ARC, and OpenCL.
- Delayed ODR-use marking is subtle. `MaybeODRUseExprs`, non-ODR-use rewrites, CUDA potential ODR-use handling, and lambda potential captures must stay synchronized.
- `RebuildUnknownAnyExpr::resolveDecl` mutates declaration types directly; the comment flags this as IR-gen-friendly but dangerous.
- The `ChooseExprClass` branch appears suspicious in this chunk: both `LHS` and `RHS` are rebuilt from `CE->getLHS()`, while later `RHS` falls back to `CE->getRHS()`. That may be intentional only if unavailable context explains it, but as shown it looks like a copy/paste risk.
- Recovery behavior depends on `RecoveryAST` and SFINAE context; changing it can alter downstream diagnostics and tooling ASTs.
- Many routines rebuild AST nodes while preserving template args, value kind, object kind, and dependence bits. Missing one update can affect codegen or later semantic checks.

**Study Notes**

- Read capture handling in two phases: first outward search determines whether capture is needed and possible; second inward pass materializes captures and computes `CaptureType` / `DeclRefType`.
- `BuildAndDiagnose` controls whether functions only test feasibility or actually emit diagnostics and mutate capture state.
- `DeclRefType` is the type seen when referring to the captured variable; `CaptureType` is the storage/member type used by the closure or capture context.
- Lambda by-copy captures may add `const` to `DeclRefType` depending on `lambdaCaptureShouldBeConst`.
- Non-ODR-use handling is intentionally delayed until enough expression context is known, especially around lvalue-to-rvalue conversion and constant expressions.
- Placeholder expression handling is a semantic cleanup stage: unresolved overloads, bound members, pseudo-objects, builtin functions, and unknown-any expressions cannot pass through ordinary expression checking unchanged.
- Runtime diagnostics must respect evaluation context; `DiagRuntimeBehavior` is the visible gate for avoiding false positives in unevaluated or constant-evaluated contexts.
