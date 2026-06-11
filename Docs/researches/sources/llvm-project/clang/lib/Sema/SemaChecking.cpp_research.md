# Research: sources/llvm-project/clang/lib/Sema/SemaChecking.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaChecking.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaChecking.cpp/chunk-f2a2efeaa342-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaChecking.cpp/chunk-f2a2efeaa342-00002-of-00003_research.md` |
| 3 | 524288-652949 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaChecking.cpp/chunk-f2a2efeaa342-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f2a2efeaa342-00001-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaChecking.cpp`

**Purpose:**  
This chunk implements a large part of Clang Sema’s “extra semantic checking” layer, especially checking calls to builtins, fortified libc-like functions, atomics, format strings, OpenCL/HLSL/target builtins, pointer-auth intrinsics, vector/matrix builtins, variadic calls, and call-site attribute diagnostics. It sits after basic type-system enforcement and rewrites/annotates AST nodes when builtin semantics require special argument conversion or result typing.

**Important symbols and behavior:**

- Argument-count helpers: `Sema::checkArgCountAtLeast`, `checkArgCountAtMost`, `checkArgCountRange`, `checkArgCount`.
- Builtin validators include:
  - `BuiltinAnnotation`, `BuiltinMSVCAnnotation`, `BuiltinAddressof`, `BuiltinFunctionStart`.
  - `BuiltinAlignment` for `__builtin_is_aligned`, `align_up`, `align_down`.
  - `BuiltinOverflow` for checked overflow builtins and C23 `ckd_*` macro-sensitive behavior.
  - `BuiltinDumpStruct` plus `BuiltinDumpStructGenerator`, which synthesizes printf-like calls via `PseudoObjectExpr`.
  - Pointer authentication checks: `checkPointerAuthEnabled`, `checkPointerAuthKey`, `checkPointerAuthValue`, `PointerAuthStrip`, `PointerAuthSignOrAuth`, etc.
  - Lifetime/object builtins: `BuiltinLaunder`, `BuiltinIsWithinLifetime`, `BuiltinTriviallyRelocate`.
  - Masked vector memory builtins: `BuiltinMaskedLoad`, `Store`, `Gather`, `Scatter`.
  - Generic bit builtins: `BuiltinBswapg`, `BuiltinBitreverseg`, `BuiltinPopcountg`, `BuiltinCountZeroBitsGeneric`, `BuiltinStdCBuiltin`, `BuiltinRotateGeneric`.
- Central dispatcher: `Sema::CheckBuiltinFunctionCall`, a large `switch` over `BuiltinID`, delegates to builtin-specific validators and target-specific Sema modules.
- Target-specific integration: `Sema::CheckTSBuiltinFunctionCall` dispatches by `llvm::Triple::ArchType` to `SemaARM`, `SemaX86`, `SemaRISCV`, `SemaOpenCL`, `SemaAMDGPU`, `SemaNVPTX`, etc.
- Call-site checks:
  - `Sema::checkCall`, `CheckFunctionCall`, `CheckPointerCall`, `CheckOtherCall`.
  - Format checking via `FormatAttr`, `FormatMatchesAttr`, and `CheckedVarArgs`.
  - Non-null diagnostics via `CheckNonNullExpr`, `CheckNonNullArgument`, `CheckNonNullArguments`.
  - Alignment checks via `CheckArgAlignment`.
  - Lifetime capture attributes via `checkLifetimeCaptureBy`.
- Atomic handling:
  - `Sema::BuildAtomicExpr` maps C11/OpenCL/HIP/GNU/scoped atomic APIs into `AtomicExpr`.
  - Validates pointer types, atomic object types, memory order constants, sync scopes, constness, ARC ownership, address-discriminated pointer-auth qualifiers, and unsupported `_BitInt`.
  - `BuiltinAtomicOverloaded` handles legacy `__sync_*` overload selection by pointee size.
  - HIP atomics emit deprecation diagnostics and possible fix-its via `DiagnoseDeprecatedHIPAtomic`.
- Fortify diagnostics:
  - `Sema::checkFortifiedBuiltinMemoryFunction` estimates source/destination sizes for libc memory/string functions and emits overflow/truncation warnings.
  - Uses `DiagnoseAsBuiltinAttr`, `PassObjectSizeAttr`, object-size evaluation, string-length evaluation, and format-string parsing.
- Format-string infrastructure visible at the end:
  - `ScanfDiagnosticFormatHandler`, `EstimateSizeFormatHandler`, `ProcessFormatStringLiteral`.
  - `FormatStringLiteral` supports offsetted string literals.
  - The chunk ends inside `checkFormatStringExpr`, so the format checker implementation is incomplete in this view.

**Dependencies:**  
This file is deeply coupled to Clang AST, Sema, diagnostics, target info, builtin metadata, and format-string analyzers. It includes many architecture-specific Sema headers (`SemaARM`, `SemaX86`, `SemaRISCV`, etc.), AST nodes (`CallExpr`, `StringLiteral`, `AtomicExpr`, `PseudoObjectExpr`), type utilities, `TargetInfo`, `llvm::Triple`, `llvm::APSInt`, `APFloat`, and generated builtin definitions via `clang/Basic/Builtins.inc`.

**Integration role:**  
This is a central semantic gate for calls after parsing and overload/type formation. It validates language and target rules that cannot be expressed by ordinary function prototypes, mutates `CallExpr` arguments after implicit conversions, sets builtin result types, creates specialized AST nodes such as `AtomicExpr`, `ShuffleVectorExpr`, `ConvertVectorExpr`, and emits diagnostics that later stages rely on instead of rediscovering invalid constructs.

**Risks and sharp edges:**

- The dispatcher is large and order-sensitive; adding a builtin in the wrong branch can skip target checks or apply generic checking incorrectly.
- Many checks intentionally defer for dependent expressions; template instantiation behavior must be considered when changing diagnostics.
- Several routines mutate the AST in place, so failed checks after partial mutation can create subtle downstream assumptions.
- Fortify and format-size estimates are conservative and depend on constant evaluation; diagnostics can change with small shifts in constant folding.
- Atomic handling has many API families with different argument ordering and type rules; regressions could affect ABI lowering or emitted IR shape.
- Target-specific builtin IDs overlap, so `CheckTSBuiltinFunctionCall` deliberately dispatches only for the active target or auxiliary target.

**Study notes:**

- Start with `Sema::CheckBuiltinFunctionCall`; most helper functions exist to serve one or more cases in that switch.
- For ABI/binary-tooling relevance, focus on atomics, pointer authentication, varargs/`va_start`, target builtins, SME diagnostics, object format checks, and memory/string builtin fortify behavior.
- For diagnostics behavior, track whether helpers return `true` for error, `ExprError()` for invalid expression, or the rewritten expression result.
- For AST rewriting patterns, compare `BuiltinShuffleVector`, `BuiltinDumpStruct`, `BuildAtomicExpr`, and `BuiltinInvoke`; each replaces ordinary calls with more semantic AST forms.

### Chunk 2: `chunk-f2a2efeaa342-00002-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaChecking.cpp` (chunk)

**Purpose**
This chunk is the core of Clang Sema’s warning/error logic for:
- format-string validation (`printf`/`scanf`/`NSString`/`os_log`/kernel variants),
- suspicious libc/memory API usage,
- misuse of `abs`/`std::max`,
- invalid `free` arguments,
- return-value sanity checks,
- float equality diagnostics,
- mixed-sign / tautological comparisons,
- lossy implicit conversions and bitfield truncation.

It sits in semantic analysis, after AST/type formation but before codegen, and relies heavily on constant evaluation plus target/language mode checks.

**Important symbols and configuration**
- `checkFormatStringExpr(...)`: recursively decides whether an expression is a usable format literal, including conditionals, const variables, `FormatArgAttr` forwarding, ObjC messages, literal pointer arithmetic, and const-evaluated expressions.
- `maybeConstEvalStringLiteral(...)`: folds an expression to an lvalue-backed `StringLiteral` when possible.
- `Sema::GetFormatStringType*`, `CheckFormatArguments(...)`, `CheckMissingFormatAttribute(...)`: map attribute spellings to internal `FormatStringType`, drive validation, and even synthesize implicit `format` / `format_matches` attrs with fix-its.
- `CheckFormatHandler`: shared diagnostic scaffold for format parsing, source locations, argument coverage, and note emission.
- `CheckPrintfHandler`, `CheckScanfHandler`: specifier-specific validation for width/precision args, flags, length modifiers, ObjC extensions, OSLog/OSTrace rules, FreeBSD kernel extensions, and argument type matching.
- `EquatableFormatArgument`, `DecomposePrintfHandler`, `CompareFormatSpecifiers(...)`: decompose format strings into comparable specifier streams for `format_matches` / compatibility checking.
- `Sema::CheckFormatStringsCompatible`, `ValidateFormatString`, `FormatStringHasSArg`: reusable API entry points for other Sema paths.
- Math/library checks: `CheckAbsoluteValueFunction`, `CheckInfNaNFunction`, `CheckMaxUnsignedZero`.
- Memory/string checks: `CheckMemaccessArguments`, `CheckSizeofMemaccessArgument`, `CheckStrlcpycatArguments`, `CheckStrncatArguments`.
- Lifetime/API misuse: `CheckFreeArguments`, `CheckReturnValExpr`.
- Numeric diagnostics: `CheckFloatComparison`, `IntRange`, `TryGetExprRange`, `AnalyzeComparison`, `AnalyzeAssignment`, `CheckImplicitConversion`.

**Dependencies**
- AST and constant folding: `Expr::EvaluateAs*`, `APValue`, `APSInt`, `APFloat`, `QualType`, `Decl`/`Expr` subclasses.
- Target/language configuration: `TargetInfo`, triples, C/C++/ObjC/HLSL/OpenCL/SVE/RVV flags, Darwin-specific typedef handling.
- Format parser subsystems: `analyze_format_string`, `analyze_printf`, `analyze_scanf`.
- Diagnostics plumbing: `Sema::Diag`, `PartialDiagnostic`, `FixItHint`, `SourceManager`, `Lexer`.
- Attributes and builtins: `FormatAttr`, `FormatMatchesAttr`, `FormatArgAttr`, builtin IDs, ObjC NSAPI helpers, overflow-behavior types.

**Integration role**
This code is a centralized semantic guardrail layer. Call checking, attribute checking, and implicit cast analysis funnel through these helpers to turn typed AST nodes into high-signal diagnostics with fix-its. The format-string path is especially integrated: attribute metadata, constant evaluation, and parser results all converge here.

**Risks**
- Heuristic-heavy logic means false-positive/false-negative balance is delicate, especially around macros, typedef sugar, promoted arguments, constant folding, and cross-language behavior.
- Many target/platform special cases exist (`Darwin`, `Android`, `Fuchsia`, `OSLog`, `ObjC BOOL`, `SVE/RVV`), so edits can silently regress one environment.
- `IntRange` / `TryGetExprRange` underpin multiple warnings; mistakes there can broaden or suppress many diagnostics at once.
- This chunk is only partial: it begins mid-format-expression handling and ends mid-conditional-conversion logic, so full control flow/context is not visible here.

**Study notes**
- Best entry points for reading are `Sema::CheckFormatArguments`, `Sema::CheckMemaccessArguments`, and `Sema::CheckImplicitConversion`; each fans into a major warning family.
- For format checking, follow the pipeline:
  `CheckFormatArguments` -> `checkFormatStringExpr` -> `CheckFormatString` -> `CheckPrintfHandler` / `CheckScanfHandler`.
- For comparison/conversion warnings, `IntRange` and `TryGetExprRange` are the key abstraction: they approximate value ranges to prove tautologies and narrowing/sign issues.
- Many diagnostics intentionally degrade to notes/fix-its instead of hard errors; severity often depends on call kind, target, or whether the type would be invalid for varargs/codegen.

### Chunk 3: `chunk-f2a2efeaa342-00003-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaChecking.cpp`

Partial chunk of Clang semantic checking implementation. This section covers diagnostics and semantic validation around implicit conversions, expression completion, sequencing, array bounds, Objective-C ARC assignment safety, layout/type-tag compatibility, packed-member alignment, vector/matrix builtins, and TCB enforcement.

**Purpose**

This code implements many `Sema` checks that run after or during expression construction:

- implicit conversion diagnostics, including integer/sign/float conversions, bool-like conversions, atomic implicit sequence consistency warnings, and conditional/comma handling
- completed-expression checks: implicit conversions, unsequenced operations, and integer overflow
- warnings for always-non-null pointer expressions, empty statement bodies, self-move, cast alignment, array bounds, unsafe Objective-C assignments, packed member address-taking, and TCB violations
- validation/type-setting for selected builtin calls, especially vector math and matrix load/store builtins
- helper logic for layout compatibility and `argument_with_type_tag` / `type_tag_for_datatype`

**Important Symbols**

- `AnalyzeImplicitConversionsWorkItem`: work-list item for non-recursive expression traversal.
- `AnalyzeImplicitConversions(...)`: central data-recursive walker for implicit conversion diagnostics.
- `CheckBoolLikeConversion`: C-only bool-like conversion warning helper.
- `Sema::CheckImplicitConversions`, `Sema::CheckCompletedExpr`: public integration points for expression-level checking.
- `SequenceChecker`: visitor that detects unsequenced modifications/uses of the same object.
- `SequenceTree`: internal region model used by `SequenceChecker` to represent sequencing relationships.
- `Sema::DiagnoseAlwaysNonNullPointer`: warns on `this`, functions, arrays, references, `nonnull`, and `returns_nonnull` values used as nullable/bool pointers.
- `Sema::CheckForIntOverflow`: evaluates expression subtrees for overflow.
- `Sema::CheckParmsForFunctionDef`: validates function definition parameters.
- `getBaseAlignmentAndOffsetFromLValue`, `getBaseAlignmentAndOffsetFromPtr`: infer alignment and constant offsets for cast-alignment diagnostics.
- `Sema::CheckCastAlign`: emits `-Wcast-align`.
- `Sema::CheckArrayAccess`: diagnoses compile-time-detectable out-of-bounds array/pointer arithmetic.
- `Sema::checkUnsafeAssigns`, `Sema::checkUnsafeExprAssigns`: Objective-C ARC weak/assign lifetime diagnostics.
- `Sema::DiagnoseEmptyStmtBody`, `Sema::DiagnoseEmptyLoopBody`: `-Wempty-body` checks.
- `Sema::DiagnoseSelfMove`: detects `x = std::move(x)` and equivalent static-cast/member cases.
- `isLayoutCompatible`, `Sema::IsLayoutCompatible`: C++ layout compatibility helpers.
- `Sema::IsPointerInterconvertibleBaseOf`: standard-layout pointer interconvertibility check.
- `FindTypeTagExpr`, `GetMatchingCType`, `Sema::CheckArgumentWithTypeTag`: type-tag validation path.
- `Sema::RefersToMemberWithReducedAlignment`, `CheckAddressOfPackedMember`: packed member alignment diagnostics.
- `Sema::BuiltinVectorMath`, `BuiltinElementwiseMath`, `BuiltinElementwiseTernaryMath`: vector/math builtin semantic checks.
- `Sema::BuiltinMatrixTranspose`, `BuiltinMatrixColumnMajorLoad`, `BuiltinMatrixColumnMajorStore`: matrix builtin validation and result typing.
- `Sema::CheckTCBEnforcement`: warns when code marked with `enforce_tcb` calls outside its trusted computing base.

**Dependencies And Configuration**

This code depends heavily on Clang AST/Sema infrastructure:

- AST nodes: `Expr`, `BinaryOperator`, `UnaryOperator`, `CallExpr`, `CastExpr`, `InitListExpr`, `MemberExpr`, `DeclRefExpr`, `CXXOperatorCallExpr`, `CXXConstructExpr`, `ArraySubscriptExpr`, `ObjCPropertyRefExpr`, etc.
- semantic services: `Sema::Diag`, `DiagRuntimeBehavior`, `RequireCompleteType`, `RequireNonAbstractType`, `MarkFunctionReferenced`, `DiagnoseUseOfDecl`, `tryConvertExprToType`
- context/configuration: `ASTContext`, `LangOptions`, `SourceManager`, `TargetInfo`, diagnostics enablement
- LLVM utilities: `SmallVector`, `SmallDenseMap`, `SmallPtrSet`, `APSInt`, `APInt`, `StringSet`, `ArrayRef`, `SaveAndRestore`

Important language/config branches visible here:

- C vs C++ affects bool-like conversion diagnostics and sequencing rules.
- C++11/C++17/C++20 enable different sequencing rules for assignment, calls, overloaded operators, list initialization, and parenthesized list initialization.
- HLSL disables the C++ list-initialization narrowing suppression path for implicit conversions.
- Objective-C ARC lifetime checks depend on `ObjCLifetime`.
- matrix builtins require `LangOpts.MatrixTypes` and column-major layout.
- `StrictFlexArraysLevel` affects flexible-array-like bounds checking.
- diagnostics often short-circuit when ignored, in unevaluated context, in template instantiation, in macros, or for dependent expressions.

**Integration Role**

`Sema::CheckCompletedExpr` ties together several checks for a completed expression:

1. sets constant-evaluation override state
2. runs `CheckImplicitConversions`
3. runs `CheckUnsequencedOperations` when not instantiation-dependent
4. runs `CheckForIntOverflow` when not constexpr and not value-dependent

The chunk is therefore part of Clang’s semantic diagnostics layer rather than parsing or code generation. It consumes already-built AST expressions and updates diagnostics, expression argument conversions, builtin call result types, and deferred evaluation-context state.

Builtin handlers integrate with call checking by validating argument count/types, applying default conversions, mutating `CallExpr` arguments, and assigning the resulting call type.

**Risks And Edge Cases**

- Many checks intentionally skip dependent, unevaluated, macro, template-instantiation, or system-header cases to avoid false positives.
- `AnalyzeImplicitConversions` uses an explicit work list to avoid deep recursion, but several visitors still rely on controlled recursion and `runWithSufficientStackSpace`.
- `SequenceChecker` has complex C++ standard-version behavior; changing traversal order or sequencing regions can alter warnings for expressions whose definedness changed in C++17.
- Alignment inference is conservative. It falls back to pointee type alignment when base/offset tracking fails.
- Array bounds checks handle flexible arrays, unknown-size types, void pointer arithmetic, address-space width, one-past-end pointer arithmetic, and macro/system-header suppression.
- Packed-member diagnostics defer warnings through `currentEvaluationContext().MisalignedMembers`; callers can discard warnings when the resulting address is converted to a sufficiently weak type.
- Type-tag checking treats plain `char` as compatible with signed/unsigned char depending on target char signedness, despite distinct C++ types.
- Matrix load/store builtins mutate arguments after conversion and return `DependentTy` early for type-dependent expressions.

**Study Notes**

- Start with `Sema::CheckCompletedExpr`; it shows the high-level lifecycle for expression diagnostics.
- Read `AnalyzeImplicitConversions` as a work-list AST traversal with special handling for conditionals, comma expressions, explicit casts, pseudo-object expressions, assignments, comparisons, logical operators, and HLSL out arguments.
- `SequenceChecker` is the densest part: understand `UsageKind`, `UsageInfo`, `SequenceTree::Seq`, and the pre/post use-modification hooks before studying individual `Visit*` methods.
- The array-access checker has two modes: direct `BaseExpr + IndexExpr` checking and recursive expression peeling via `CheckArrayAccess(const Expr *)`.
- Builtin matrix functions are good examples of Clang Sema style: check feature flag, check argument count, perform conversions, handle dependent types, validate semantic constraints, set final `CallExpr` type.
