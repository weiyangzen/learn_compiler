# Research: sources/llvm-project/clang/lib/Sema/SemaOverload.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaOverload.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOverload.cpp/chunk-e4bbcd803b8c-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOverload.cpp/chunk-e4bbcd803b8c-00002-of-00003_research.md` |
| 3 | 524288-709783 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaOverload.cpp/chunk-e4bbcd803b8c-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e4bbcd803b8c-00001-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaOverload.cpp`

Partial chunk covering the opening and a large portion of Clang’s overload-resolution and implicit-conversion implementation in `Sema`.

**Purpose:** Implements semantic analysis support for C++ overload resolution, including standard/user-defined conversion sequence construction, ranking, diagnostics, function redeclaration overload checks, reference binding, object argument initialization, Objective-C/CUDA/HLSL/OpenCL/vector/matrix-specific conversion behavior, and template deduction failure reporting.

**Important symbols and logic:**

- `CreateFunctionRefExpr` builds a `DeclRefExpr` for an overloaded function resolution result, diagnoses use, marks references, resolves exception specs, then applies function-to-pointer decay.
- `GetConversionRank`, `GetDimensionConversionRank`, and `GetImplicitConversionName` map `ImplicitConversionKind` values to ranking/debug names, including HLSL vector/matrix-specific ranks.
- `StandardConversionSequence::setAsIdentityConversion`, `getRank`, `getNarrowingKind`, and `dump` define core representation, ranking, narrowing detection, and debug output for standard conversions.
- `TryImplicitConversion`, `TryUserDefinedConversion`, `TryCopyInitialization`, `TryListConversion`, and `TryReferenceInit` are the main conversion-sequence constructors used during overload resolution.
- `IsStandardConversion` is the central standard conversion classifier. It handles lvalue-to-rvalue, array/function decay, promotions, pointer/member pointer conversions, boolean conversions, vector/matrix conversions, C-only compatible conversions, transparent unions, atomics, overflow behavior types, OpenCL event/queue/sampler constants, fixed-point conversions, function pointer conversions, and qualification conversions.
- `IsUserDefinedConversion` enumerates constructors and conversion functions, builds an `OverloadCandidateSet`, chooses the best viable candidate, and records the selected constructor/conversion function plus before/after standard conversions.
- `CompareImplicitConversionSequences`, `CompareStandardConversionSequences`, `CompareQualificationConversions`, `CompareDerivedToBaseConversions`, and `CompareOverflowBehaviorConversions` implement overload ranking rules.
- `Sema::CheckOverload`, `Sema::IsOverload`, and `Sema::IsOverride` compare function declarations for overload/redeclaration/override identity, including function templates, constraints, explicit object parameters, CUDA attributes, `pass_object_size`, `enable_if`, ref qualifiers, and using-declaration hiding rules.
- `MakeDeductionFailureInfo` and `DeductionFailureInfo::*` convert template deduction failures into overload-candidate diagnostic storage.
- `OperatorRewriteInfo::allowsReversed` / `shouldAddReversed` support C++20 rewritten candidates for `==` and `<=>`, including suppression when a corresponding `!=` exists.
- `Sema::IsFunctionConversion` permits conversions dropping `noreturn`, `noexcept`, CFI unchecked callee state, compatible ext-parameter-info, and function effects when the adjusted canonical type matches.
- `Sema::IsPointerConversion`, `isObjCPointerConversion`, `IsBlockPointerConversion`, `IsMemberPointerConversion`, and related `Check*Conversion` functions encode pointer, Objective-C pointer, block pointer, and member-pointer conversion validity and diagnostics.
- `Sema::CompareReferenceRelationship` and `FindConversionForRefInit` implement reference compatibility and conversion-function lookup for reference initialization.
- `TryObjectArgumentInitialization` and visible start of `PerformImplicitObjectArgumentInitialization` handle implicit/explicit object parameters for member function calls.

**Dependencies:** This file depends heavily on Clang AST and Sema infrastructure: `ASTContext`, `QualType`, `Expr`, `Decl`, `CXXRecordDecl`, `FunctionDecl`, `FunctionProtoType`, `OverloadCandidateSet`, `Initialization`, `Lookup`, template deduction, diagnostics, Objective-C Sema, CUDA Sema, ARM vector helpers, and LLVM utilities such as `SmallVector`, `DenseSet`, `APFloat`, `APSInt`, and `ScopeExit`.

**Integration role:** This is a central semantic engine file. It feeds overload candidate creation/ranking, implicit conversion checking, overload diagnostics, reference initialization, member-call object binding, and language-extension compatibility. Many front-end features route through these routines before AST construction or diagnostics are finalized.

**Risks and sharp edges:**

- Conversion ranking is extremely order-sensitive; adding a new `ImplicitConversionKind` requires updating rank/name arrays and comparison logic consistently.
- Many branches are language-mode dependent: C vs C++, C++11/20/23, C23, Objective-C ARC, CUDA, HLSL, OpenCL, MSVC compatibility, NativeHalf, and target-specific vector ABIs.
- Several comments note FIXME areas around memory ownership for deduction failure data, exact standard wording, template parameter matching, reference/function binding ranking, and list-initialization ambiguity.
- Recursive conversion paths are controlled by flags like `SuppressUserConversions`; incorrect use can cause invalid overload choices or recursion.
- Objective-C lifetime and pointer conversions can be accepted but marked incompatible/warning-worthy, so callers must preserve `IncompatibleObjC` and lifetime flags.
- Reference binding and explicit object parameter logic depends on subtle value category and qualifier behavior.

**Study notes:**

- Start with `TryCopyInitialization` as the high-level dispatcher, then follow into `TryListConversion`, `TryReferenceInit`, or `TryImplicitConversion`.
- For overload ranking, read `CompareImplicitConversionSequences` first, then `CompareStandardConversionSequences`.
- For declaration identity, focus on `IsOverloadOrOverrideImpl`; it encodes many modern C++ rules including constraints and explicit object parameters.
- For extension behavior, inspect isolated helpers: `IsVectorConversion`, `IsMatrixConversion`, `IsFunctionConversion`, `isObjCPointerConversion`, and overflow behavior type helpers.
- The visible chunk ends mid-function in `PerformImplicitObjectArgumentInitialization`; conclusions about final diagnostics there require the remaining chunks.

### Chunk 2: `chunk-e4bbcd803b8c-00002-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaOverload.cpp` chunk 00002

**Purpose**

This chunk implements major parts of Clang C++/Objective-C overload resolution and contextual conversion handling. It covers contextual conversions to `bool` and Objective-C pointer types, converted constant expressions, overload candidate construction for functions/methods/templates/conversions/operators, builtin operator candidate generation, argument-dependent lookup candidate injection, and best-candidate ranking.

**Important Symbols / Configuration**

- `TryContextuallyConvertToBool`, `Sema::PerformContextuallyConvertToBool`: contextual `bool` conversion, including `nullptr -> bool` and AMDGPU predicate expansion.
- `BuildConvertedConstantExpression`, `CheckConvertedConstantExpression`, `Sema::EvaluateConvertedConstantExpression`: enforce converted constant expression rules, permitted conversion kinds, reference binding constraints, narrowing diagnostics, and constant folding.
- `Sema::PerformContextualImplicitConversion`: handles contextual class conversions to allowed target categories, with C++14 unique-target-type logic.
- `Sema::AddOverloadCandidate`, `AddMethodCandidate`, `AddTemplateOverloadCandidate`, `AddConversionCandidate`, `AddSurrogateCandidate`: populate `OverloadCandidateSet` with viability, conversions, constraints, CUDA checks, `enable_if`, explicitness, modules, address spaces, and multiversion handling.
- `BuiltinCandidateTypeSet` and `BuiltinOperatorOverloadBuilder`: collect candidate operand types and synthesize builtin operator overload candidates.
- `Sema::AddBuiltinOperatorCandidates`: dispatches builtin operator candidate generation by `OverloadedOperatorKind`.
- `Sema::AddArgumentDependentLookupCandidates`: adds ADL-discovered candidates and C++20 reversed operator candidates.
- `isBetterOverloadCandidate`: central overload ranking routine, including conversion quality, templates, constraints, rewritten candidates, deduction guides, `enable_if`, pass-object-size, CUDA preference, multiversioning, and constructor address-space tie-breaks.
- `OverloadCandidateSet::{BestViableFunction, BestViableFunctionImpl}`: selects the best viable candidate, handles deferred template candidates and ambiguity.
- Diagnostic helpers: `NoteOverloadCandidate`, `DiagnoseBadConversion`, `DiagnoseArityMismatch`, `DiagnoseBadDeduction`, `diagnoseDiagnoseIfAttrsWith`.

**Dependencies**

Visible dependencies are Clang semantic and AST infrastructure: `Sema`, `ASTContext`, `Expr`, `QualType`, `FunctionDecl`, `CXXMethodDecl`, `CXXConversionDecl`, `FunctionTemplateDecl`, `OverloadCandidateSet`, `ImplicitConversionSequence`, `StandardConversionSequence`, `ConstraintSatisfaction`, diagnostics, CUDA Sema support, Objective-C type/conversion support, HLSL parameter ABI metadata, module/linkage checks, and LLVM utilities such as `SmallVector`, `SmallSetVector`, `DenseSet`, `scope_exit`, and iterator helpers.

**Integration Role**

This code is a core overload-resolution engine for Clang Sema. It sits between name lookup/template deduction and final AST construction/diagnostics. Candidate construction records conversion sequences and failure reasons; ranking consumes those records to choose a result or diagnose ambiguity/no-viable-function. Builtin operator synthesis integrates language-standard operator rules with Clang extensions for vectors, matrices, `_BitInt`, CUDA, HLSL, Objective-C, AMDGPU, modules, and address spaces.

**Risks / Fragile Areas**

- Candidate indexing is subtle for implicit object arguments, explicit object parameters, reversed operator candidates, address-of overload sets, and template-deduced early conversions.
- Deferred template deduction requires care: some candidates are skipped initially for “perfect candidate” fast paths, but explicit specifiers, conversion templates, constructors, and dependent explicitness can disable that shortcut.
- Builtin operator generation can explode combinatorially; this chunk uses heuristics around volatile/restrict/atomic qualifiers and unique canonical type sets.
- Diagnostics depend on accurate `FailureKind`, conversion slot mapping, parameter ranges, and source locations; mistakes can produce misleading overload notes.
- CUDA, modules, address spaces, Objective-C ARC, HLSL ABI, AMDGPU predicates, and multiversioning add non-standard viability/ranking branches that can interact unexpectedly with standard C++ rules.
- The visible `sameFunctionParameterTypeLists` comparison appears to compare `Mem1` object parameter type with itself in one branch; that may be intentional typo-resistant code elsewhere, but from this chunk alone it is suspicious.

**Study Notes**

Start with `AddOverloadCandidate` / `AddMethodCandidate` to understand how candidates are populated, then read `isBetterOverloadCandidate` to see how those fields are ranked. For operator behavior, follow `AddBuiltinOperatorCandidates` into `BuiltinOperatorOverloadBuilder`. For diagnostics, trace a failure from candidate construction setting `FailureKind` into `DiagnoseBadConversion`, `DiagnoseArityMismatch`, or `DiagnoseBadDeduction`. Converted constant expression handling is relatively separate and is best read as a pipeline: build conversion sequence, apply conversion, finish full-expression, check narrowing, then evaluate constant expression.

### Chunk 3: `chunk-e4bbcd803b8c-00003-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaOverload.cpp`

This chunk covers overload-resolution diagnostics, address-of-overload resolution, overloaded call/operator construction, and AST fix-up once a winning overload has been selected. It is part of Clang Sema’s C++ semantic analysis path for calls, operators, function references, templates, CUDA/HIP overload constraints, and recovery diagnostics.

Important symbols and flows:

- `NoteFunctionCandidate`, `NoteSurrogateCandidate`, `NoteBuiltinOperatorCandidate`, `NoteAmbiguousUserConversions`: emit candidate notes after overload failure or ambiguity.
- `CompareOverloadCandidatesForDisplay`: imposes a diagnostic display order over viable and non-viable candidates, ranking arity failures, bad conversions, deduction failures, and source locations.
- `CompleteNonViableCandidate` and `OverloadCandidateSet::CompleteCandidates`: fill in missing conversion info for failed candidates so diagnostics and fix-its can be more useful.
- `OverloadCandidateSet::NoteCandidates`: emits the primary diagnostic plus sorted candidate notes, with special handling for CUDA deferred diagnostics and WebAssembly table arguments.
- `TemplateSpecCandidateSet`: stores and diagnoses failed template specialization deduction candidates.
- `AddressOfFunctionResolver`: central helper for resolving overloaded function names against a target function, function pointer, reference, or member pointer type.
- `Sema::ResolveAddressOfOverloadedFunction`, `resolveAddressOfSingleOverloadCandidate`, `ResolveSingleFunctionTemplateSpecialization`: resolve overload expressions outside ordinary call syntax.
- `AddOverloadedCallCandidate(s)`, `buildOverloadedCallSet`, `FinishOverloadedCallExpr`, `BuildOverloadedCallExpr`: build and resolve ordinary overloaded function calls.
- `CreateOverloadedUnaryOp`, `CreateOverloadedBinOp`, `CreateOverloadedArraySubscriptExpr`, `BuildOverloadedArrowExpr`: resolve overloaded operators and fall back to builtin operators where appropriate.
- `BuildCallToMemberFunction`, `BuildCallToObjectOfClassType`, `BuildCXXMemberCallExpr`: build member calls, object calls via `operator()`, and surrogate calls through conversion-to-function-pointer.
- `FixOverloadedFunctionReference`: rewrites unresolved overload AST nodes into concrete `DeclRefExpr`, `MemberExpr`, address-of expressions, or preserved wrappers.
- `shouldEnforceArgLimit`, `DiagnoseUseOfDeletedFunction`: small helpers for partial overloading and deleted-call diagnostics.

Key dependencies visible in this chunk include Clang AST/Sema types such as `FunctionDecl`, `CXXMethodDecl`, `CXXConversionDecl`, `CXXDeductionGuideDecl`, `OverloadCandidateSet`, `ImplicitConversionSequence`, `TemplateDeductionInfo`, `LookupResult`, `UnresolvedLookupExpr`, `UnresolvedMemberExpr`, and expression nodes like `CallExpr`, `CXXOperatorCallExpr`, `CXXMemberCallExpr`, `PseudoObjectExpr`, and `RecoveryExpr`. LLVM utilities used include `SmallVector`, `ArrayRef`, `stable_sort`, `sort`, `scope_exit`, `raw_string_ostream`, and `llvm_unreachable`.

Integration role:

This code sits between name lookup/template deduction and final AST construction. It takes unresolved lookup results, constructs overload candidate sets, performs viability/best-candidate selection, diagnoses failures, applies implicit conversions, enforces access/use/deleted/availability checks, and returns concrete call/operator expressions. It also integrates language-mode-specific behavior for CUDA/HIP target preference and diagnostic deferral, C++20 rewritten operators, C++23 address-of-call member rules, MSVC delayed dependent lookup recovery, ObjC ARC writeback conversion, WebAssembly table diagnostics suppression, and comparison-category synthesis for defaulted `<=>`.

Risks and sharp edges:

- Diagnostic ordering is hand-ranked; changes to `CompareOverloadCandidatesForDisplay` can alter user-visible diagnostics and tests.
- `CompleteNonViableCandidate` reconstructs conversions after failure and must keep argument, parameter, object-argument, surrogate, builtin, and reversed-operator indexing aligned.
- Address-of-overload logic has many special cases: explicit object members, static vs non-static members, pointer-to-member form, CUDA preference, multiversion functions, enable-if, constraints, and placeholder return type completion.
- Rewritten operator handling is subtle, especially reversed candidates, `operator==` returning non-bool, and `<=>` rewrites through recursive `CreateOverloadedBinOp`.
- Recovery paths intentionally build `RecoveryExpr` or dependent calls in some cases; changing these can affect downstream diagnostics and template instantiation behavior.
- Several paths emit diagnostics before returning an AST node anyway, notably deleted calls, so callers must not assume diagnostics imply no expression.
- The chunk contains spelling-sensitive diagnostic behavior and comments documenting standard rules; test impact is likely broad.

Study notes:

Read this chunk as three layers: candidate diagnostics, overload resolution entry points, and expression construction after selection. Track how `OverloadCandidateSet` flows through `Add*Candidate`, `BestViableFunction`, `NoteCandidates`, and final AST creation. Pay close attention to whether a candidate is a real function, surrogate, builtin, member function, explicit-object member, template specialization, rewritten operator, or CUDA-filtered candidate, because most branches exist to preserve that distinction.
