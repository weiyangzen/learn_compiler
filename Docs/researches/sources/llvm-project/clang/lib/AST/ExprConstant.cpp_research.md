# Research: sources/llvm-project/clang/lib/AST/ExprConstant.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/AST/ExprConstant.cpp`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ExprConstant.cpp/chunk-fa07058c152a-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ExprConstant.cpp/chunk-fa07058c152a-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ExprConstant.cpp/chunk-fa07058c152a-00003-of-00004_research.md` |
| 4 | 786432-837426 | `Docs/researches/chunks/sources/llvm-project/clang/lib/AST/ExprConstant.cpp/chunk-fa07058c152a-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fa07058c152a-00001-of-00004`

## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp`

Partial view of Clang’s AST constant-expression evaluator. This chunk establishes most of the evaluator’s runtime model: symbolic lvalues/subobjects, constexpr call frames, temporary/cleanup lifetime handling, storage lookup, statement execution, and many scalar / aggregate / pointer operation helpers. It is the core machinery that later expression-specific evaluators build on.

- **Purpose**
  - Implements compile-time evaluation over `Expr` / `Stmt` trees, producing `APValue` results plus diagnostics, side-effect tracking, and “not a constant expression” notes.
  - Models C++ object identity and lifetime precisely enough for constexpr rules: subobjects, base classes, arrays, temporaries, union active members, construction/destruction phases, and dynamic allocations.
  - Supports both conformance checking and opportunistic folding via `EvaluationMode`, speculative evaluation, and “potential constant expression” paths.

- **Important symbols and configuration**
  - `EvalInfo`: central evaluation state. Tracks call stack, step/call limits, cleanup stack, current declaration under evaluation, speculative depth, heap allocations, constructor/destructor phases, and langopt-sensitive behavior such as `EnableNewConstInterp`.
  - `CallStackFrame`: constexpr frame with caller link, callee, `this`, argument mapping (`CallRef`), temporary storage, temp versioning, and lambda capture metadata.
  - `SubobjectDesignator`: symbolic path into an object (`Entries`, array/base/member navigation, one-past-end, unsized array state, most-derived metadata). Used to validate and adjust lvalues.
  - `LValue`: symbolic address = base + byte offset + `SubobjectDesignator` + null/invalid/constexpr-unknown flags. This is the main pointer/reference representation in constant eval.
  - `Cleanup`, `ScopeRAII<Block|FullExpression|Call>`: lifetime/destructor scheduling for temporaries and parameters.
  - `CompleteObject`, `findCompleteObject`, `findSubobject`, `extractSubobject`, `modifySubobject`: bridge from symbolic lvalue paths to actual `APValue` storage.
  - Statement interpreter: `EvaluateStmt`, `EvaluateSwitch`, `EvaluateLoopBody`, `EvaluateCond`, `EvaluateVarDecl`, `EvaluateDecl`.
  - Conversion / arithmetic helpers: `HandleFloatToIntCast`, `HandleIntToFloatCast`, `HandleIntToIntCast`, `handleIntIntBinOp`, `handleFloatFloatBinOp`, vector helpers, aggregate construction helpers, `handleLValueToRValueConversion`, `handleAssignment`, `handleCompoundAssignment`, `handleIncDec`.
  - Object-model operations: `HandleLValueBase`, `HandleLValueMember`, `CastToBaseClass`, `CastToDerivedClass`, `HandleDynamicCast`, `HandleVirtualDispatch`, `HandleCovariantReturnAdjustment`, `MaybeHandleUnionActiveMemberChange`.
  - Limits / safety checks:
    - `ConstexprStepLimit`, `ConstexprCallDepth`
    - array-size guards in `CheckArraySize`
    - heap allocation count via `DynamicAllocLValue::getMaxIndex`
    - memory leak note via `CheckMemoryLeaks`

- **Dependencies visible here**
  - Heavy use of Clang AST/value infrastructure: `APValue`, `ASTContext`, `Expr`, `Stmt`, `RecordLayout`, `Type`, `Decl` families, `OptionalDiagnostic`, target info, builtin IDs.
  - Uses `interp::State` / `interp::Frame` from `ByteCode/*` as the evaluator state/frame base classes.
  - Uses LLVM numerics and containers: `APSInt`, `APFloat`, `APFixedPoint`, `DenseMap`, `SmallVector`, `TimeTraceScope`, `SaveAndRestore`, etc.
  - Diagnostics are deeply integrated through `FFDiag`, `CCEDiag`, and source-location notes.

- **Integration role**
  - This file is the semantic execution engine underneath `Expr::Evaluate*`-style APIs. Other AST/Sema code can ask whether an expression is constant, fold it to `APValue`, or diagnose why it is not.
  - It sits between AST semantics and lower-level constant data representation: AST nodes drive control flow; `APValue` stores folded objects/values.
  - The file also bridges old evaluator logic with the experimental interpreter path via `EnableNewConstInterp`.

- **Notable behavior in this chunk**
  - C++ rules are version-gated throughout: C++11/14/20/23, DRs, P2280R4 constexpr-unknown references/pointers, `consteval`, `[[msvc::constexpr]]`, CUDA restrictions, OpenCL shifts, HLSL aggregate/vector casting.
  - References/pointers can be represented without material storage when only symbolic identity is needed; actual reads go through `findCompleteObject` + `findSubobject`.
  - Dynamic type / virtual dispatch are modeled using construction-phase state, but virtual-base-heavy cases are explicitly rejected here.
  - Union lifetime changes for simple assignment are modeled explicitly per C++20 union rules.
  - String literal access is optimized via direct character extraction without materializing a full array `APValue`.

- **Risks / tricky areas**
  - Very high semantic density: object lifetime, cv-qualification propagation, base/field path truncation, and pointer arithmetic all interact; small bugs here can miscompile constexpr or misdiagnose invalid code.
  - `SubobjectDesignator` invariants are subtle, especially around one-past-end, unsized arrays, virtual bases, and most-derived tracking.
  - `SpeculativeEvaluationRAII` and cleanup/version stacks are correctness-critical; leaking state across speculative paths would be hard to debug.
  - Statement evaluation and side-effect recovery (`noteFailure`, `noteSideEffect`) intentionally keep going in some cases; this makes control/data-flow reasoning nontrivial.
  - Aggregate/flattening helpers for vectors/matrices/records/arrays are shape-sensitive and easy to break when extending type support.
  - Many paths intentionally “fold but not constant-expr”; callers must distinguish folding success from language-rule success.

- **Study notes**
  - Read this chunk in layers:
    1. `EvalInfo` / `CallStackFrame`
    2. `SubobjectDesignator` + `LValue`
    3. `findCompleteObject` / `findSubobject`
    4. lvalue-to-rvalue / assignment / inc-dec / compound assign
    5. statement interpreter
    6. dynamic cast / virtual dispatch / union lifetime helpers
  - Good anchor functions for tracing behavior:
    - `handleLValueToRValueConversion`
    - `findCompleteObject`
    - `findSubobject`
    - `EvaluateStmt`
    - `EvaluateVarDeclInit`
    - `CheckLValueConstantExpression`
  - This is only chunk 1/4: many `Evaluate*` frontends are declared here but implemented later in the file.

### Chunk 2: `chunk-fa07058c152a-00002-of-00004`

## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp`

This chunk implements a large part of Clang’s AST constant evaluator for C/C++ expressions, focused on calls, constructors/destructors, dynamic allocation, bit-casts, lvalue/pointer/member-pointer evaluation, record/temporary evaluation, and vector constexpr folding.

Important symbols and roles:

- `HandleFunctionCall`, `HandleConstructorCall`, `HandleDestructionImpl`, `HandleDestruction`: execute constexpr function bodies, constructors, destructors, and pseudo-destructors using `CallStackFrame`, `StmtResult`, `EvaluateStmt`, and APValue-backed object state.
- `handleTrivialCopy`: special-cases defaulted trivial copy/move construction and assignment by copying APValue object representation, especially for unions.
- `HandleOperatorNewCall`, `HandleOperatorDeleteCall`, `CheckDeleteKind`: model constexpr heap allocation/deallocation through `std::allocator` and C++20 `new` rules, tracking dynamic allocations in `EvalInfo`.
- `BitCastBuffer`, `APValueToBufferConverter`, `BufferToAPValueConverter`: implement constexpr `bit_cast` by converting APValues to target-layout byte buffers and back, including endian handling, arrays, records, vectors, complex values, floats, and integers.
- `ExprEvaluatorBase`: shared visitor base for expression evaluation, handling conditionals, calls, casts, cleanups, temporary scopes, member-pointer access, statement expressions, and common diagnostics.
- `LValueExprEvaluatorBase` / `LValueExprEvaluator`: evaluate lvalues, members, array subscripts, dereferences, references, lambda captures, temporaries, compound literals, typeid/uuid, assignments, and pre/post inc-dec.
- `PointerExprEvaluator`: evaluate pointer prvalues, pointer arithmetic, address-of, casts, `this`, `new`, `source_location`, `SYCLUniqueStableNameExpr`, selected builtins, and memcpy/memmove/memchr-style operations.
- `MemberPointerExprEvaluator`: evaluates member pointer constants and base/derived member-pointer casts.
- `RecordExprEvaluator`: evaluates record prvalues, aggregate initialization, constructor calls, inherited constructors, lambda closure objects, initializer lists, union initialization, and zero-initialization.
- `TemporaryExprEvaluator`: materializes record temporaries into APValue storage.
- `VectorExprEvaluator`: evaluates vector constants, vector casts, vector init lists, unary/binary vector ops, and many target-specific x86 builtin folds.

Visible dependencies:

- Clang AST types: `Expr`, `CallExpr`, `CastExpr`, `CXXConstructExpr`, `CXXNewExpr`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `RecordDecl`, `FieldDecl`, `VarDecl`, `QualType`, `ASTContext`.
- Constant-evaluation state: `EvalInfo`, `CallStackFrame`, `CallRef`, `APValue`, `LValue`, `MemberPtr`, `DynAlloc`, `CompleteObject`.
- RAII helpers: `CallScopeRAII`, `FullExpressionRAII`, `BlockScopeRAII`, `ThisOverrideRAII`, `TempVersionRAII`, `SpeculativeEvaluationRAII`.
- LLVM primitives: `APInt`, `APSInt`, `APFloat`, `SmallVector`, `ArrayRef`, endian utilities, arithmetic helpers such as `APIntOps`.
- Diagnostics are emitted through `Info.FFDiag`, `Info.CCEDiag`, and `Info.Note`.

Integration role:

This code is the execution engine behind Clang’s constant folding and constexpr evaluation for many AST node kinds. It bridges parsed AST constructs to APValue state, enforces language-version-specific constexpr rules, models object lifetimes, and emits diagnostics when an expression cannot be a constant expression. It also plugs target ABI details into evaluation through record layouts, alignment, endian-aware object representation, and target builtin IDs.

Risks and sharp edges:

- Lifetime modeling is subtle: construction/destruction, placement new, union active members, lambda captures, reference members, and temporary scopes all mutate APValue state.
- `Info.noteFailure()` paths intentionally keep evaluating in some modes, so changes must preserve failure-vs-diagnostic behavior.
- `bit_cast` correctness depends on target layout, endian conversion, padding/indeterminate bytes, unsupported bit-fields, and APValue kind coverage.
- Dynamic allocation support is deliberately constrained; operator new/delete handling depends on `std::allocator` caller detection and exact allocation kind checks.
- Vector builtin folding is high risk: many x86 cases encode lane widths, mask semantics, signedness, saturation, shuffle control bits, and rounding behavior by hand.
- C++ standard mode checks matter throughout: C++14 mutation, C++20 constexpr allocation/destruction, C++26 void* and placement-new relaxations, and MS constexpr behavior are all visible.

Study notes:

- Track the flow as `Evaluate*` helpers dispatch into visitor classes, which ultimately write `APValue` results or mutate an `LValue` target.
- `This`, `ResultSlot`, and `APValue &Result` are central to in-place construction and elidable temporaries.
- Constructor and destructor evaluators use RAII objects to tell `EvalInfo` which subobjects are under construction or destruction.
- APValue is both a value representation and a lifetime marker: assigning `APValue()` often means the object lifetime has ended or storage is reset.
- The evaluator repeatedly separates “is this allowed in constexpr?” from “can we still fold it for diagnostics or extension behavior,” using `FFDiag`, `CCEDiag`, and speculative evaluation.

### Chunk 3: `chunk-fa07058c152a-00003-of-00004`

## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp` Chunk Notes

**Purpose:** This chunk implements large parts of Clang AST constant expression evaluation for vectors, matrices, arrays, integers, fixed-point, floating-point, complex values, atomics, and void expressions. It folds many language constructs and target builtins into `APValue`, `APSInt`, `APFloat`, `APFixedPoint`, `LValue`, and `ComplexValue` representations.

**Important symbols and behavior:**
- `VectorExprEvaluator` handles target/vector builtins, including many X86 intrinsics: PCLMULQDQ, GFNI affine/mul, vector inserts/extracts, byte shifts, align/permute/shuffle operations, mask compares, min/max FP intrinsics, and float-to-half conversion.
- `VisitConvertVectorExpr`, `VisitShuffleVectorExpr`, and `handleVectorShuffle` evaluate vector conversions and `__builtin_shufflevector`; `-1` shuffle masks are rejected in constexpr because top-level indeterminate `APValue` is not allowed.
- `MatrixExprEvaluator` evaluates constant matrix casts and initializer lists, including HLSL aggregate splat and elementwise casts.
- `ArrayExprEvaluator` evaluates array initialization, string literal initialization, array fillers, `EmbedExpr`, `ArrayInitLoopExpr`, array construction, and HLSL aggregate/elementwise casts.
- `IntExprEvaluator` is central for integer constant evaluation. It supports literals, enum constants, traits, `sizeof`/`alignof`, pointer-to-integer GNU extensions, builtin folding, binary/unary operators, casts, pointer comparison/subtraction, and diagnostics for invalid constexpr behavior.
- `FixedPointExprEvaluator` implements fixed-point literals, casts, unary ops, arithmetic, shifts, division-by-zero checks, and overflow handling.
- `FloatExprEvaluator` evaluates floating literals, arithmetic, casts, and FP builtins such as `inf`, `nan`, `fabs`, `copysign`, `fmin/fmax`, `fmaximum_num/fminimum_num`, FMA, and an X86 vector float extract.
- `ComplexExprEvaluator` evaluates complex literals, casts, arithmetic, `_Complex` init lists, and `__builtin_complex`.
- `AtomicExprEvaluator` mainly handles `CK_NonAtomicToAtomic` and zero initialization for atomic-wrapped values.
- `VoidExprEvaluator` handles `void` constant evaluation, `__builtin_assume`, operator delete, and constexpr `delete`.
- `Evaluate`, `EvaluateInPlace`, `EvaluateAsRValue`, and `FastEvaluateAsRValue` are dispatch/entry helpers that select the appropriate evaluator by expression type.

**Notable builtin/configuration coverage:**
- X86 SIMD/vector folding includes carry-less multiply, GFNI, AVX lane shuffles/inserts, byte alignment, permutes, vector mask logic, CRC32C, BMI bit extraction/deposit/extract, AVX-512 mask tests, and vector compare masks.
- Generic builtins include object size, dynamic object size, constant-p, classify-type, bit reverse, byte swap, clz/ctz/popcount/parity, rotate, C23 `stdc_*` bit builtins, overflow arithmetic, reduce operations, string/memory comparisons, strlen/wcslen, atomic lock-free checks, and alignment helpers.
- Floating-point behavior depends on `FPOptions`, constrained FP mode, target NaN encoding, and active rounding mode.
- Object-size evaluation uses `LValue` designators, object layout, flexible array member rules, alloc-size metadata, and conservative fallbacks.

**Dependencies visible in this chunk:**
- LLVM ADTs and numerics: `APValue`, `APInt`, `APSInt`, `APFloat`, `APFixedPoint`, `SmallVector`, `ArrayRef`, `std::optional`.
- Clang AST and semantic structures: `Expr`, `CallExpr`, `CastExpr`, `BinaryOperator`, `UnaryOperator`, `VectorType`, `ConstantMatrixType`, `ConstantArrayType`, `RecordDecl`, `FieldDecl`, `ASTRecordLayout`, `QualType`, `ASTContext`.
- Evaluation infrastructure: `EvalInfo`, `LValue`, `SubobjectDesignator`, `SpeculativeEvaluationRAII`, `FullExpressionRAII`, diagnostics via `FFDiag`, `CCEDiag`, `Error`, and `Success`.
- Target and ABI-sensitive information from `ASTContext`/`TargetInfo`: type sizes, alignment, atomic inline width, EH data register numbers, NaN encoding, pointer width, record layout.

**Integration role:**
- This code is part of Clang’s interpreter/constant folder for AST expressions. It bridges parsed/semantic AST nodes to constant `APValue` results used by constexpr checking, folding, diagnostics, builtin folding, and likely later IR/codegen decisions.
- The evaluator is highly type-directed: top-level `Evaluate` dispatches by expression type, while specialized evaluators recursively call common helpers such as `EvaluateInteger`, `EvaluateFloat`, `EvaluateVector`, `EvaluatePointer`, `EvaluateArray`, and `EvaluateRecord`.
- Target-specific builtin folding is embedded directly in expression evaluation, making this file a compatibility layer between source-level intrinsics and their compile-time semantics.

**Risks and sharp edges:**
- Many X86 intrinsic cases manually decode immediates, lane sizes, masks, and element widths; off-by-one or wrong lane interpretation would silently misfold constexpr intrinsic results.
- Several cases assume vector lengths, element widths, or power-of-two masks via `assert`; invalid ASTs may crash in assertions rather than produce recoverable diagnostics.
- Pointer comparison/subtraction logic is deliberately conservative but complex; it depends on designator validity, object bases, flexible array rules, weak symbols, string literal overlap, zero-sized objects, and one-past-end handling.
- `__builtin_object_size` behavior is compatibility-sensitive and has multiple fallback modes depending on `Type`, side effects, allocation metadata, invalid bases, and flexible array members.
- Floating and complex arithmetic must preserve language and target semantics around NaNs, infinities, signaling NaNs, constrained FP, rounding modes, and Annex G complex rules.
- Some behavior is explicitly GNU/MS/X86 extension folding, so changes can affect compatibility with GCC/MSVC expectations.
- `DataRecursiveIntBinOpEvaluator` avoids stack overflow for deep binary expressions; modifying integer binary evaluation without respecting this path could reintroduce recursion risks.
- Array initialization mutates internal `APValue` representation based on initialized element count and filler semantics; incorrect resizing/copying can corrupt later initializer references.

**Study notes:**
- Start with the dispatch flow: `EvaluateAsRValue` → `Evaluate` → type-specific evaluator.
- For integer work, study `IntExprEvaluator::VisitBuiltinCallExpr`, `VisitBinaryOperator`, and `DataRecursiveIntBinOpEvaluator`.
- For aggregate initialization, study `ArrayExprEvaluator::VisitCXXParenListOrInitListExpr` and `VisitCXXConstructExpr`.
- For target intrinsic folding, inspect each switch case against the hardware intrinsic semantics; this chunk contains many hand-written bit/lane transformations.
- Diagnostics are part of semantics here: many failures intentionally emit constexpr notes instead of merely returning `false`.
- HLSL support appears integrated across scalar, vector, matrix, and array evaluators through aggregate splat, elementwise cast, vector/matrix truncation, and array rvalue handling.

### Chunk 4: `chunk-fa07058c152a-00004-of-00004`

## `sources/llvm-project/clang/lib/AST/ExprConstant.cpp`

This chunk exposes Clang AST constant-evaluation entry points and several helper paths for integral constant expressions, object/string size folding, initializer/destructor evaluation, and lifetime builtins. It is the public-facing tail of the constant evaluator: `Expr::*` APIs create `EvalInfo`, select an `EvaluationMode`, optionally delegate to the newer constexpr interpreter, then validate results with constant-expression checks.

Important symbols and flows:

- `Expr::EvaluateAsRValue`, `EvaluateAsBooleanCondition`, `EvaluateAsInt`, `EvaluateAsFixedPoint`, `EvaluateAsFloat`, `EvaluateAsLValue` are API wrappers around lower-level evaluator routines such as `::EvaluateAsRValue`, `::EvaluateAsInt`, `EvaluateLValue`, and `HandleConversionToBool`.
- `Expr::EvaluateAsConstantExpr` evaluates full constant expressions, including temporary materialization via `MaterializeTemporaryExpr`, full-expression cleanup through `FullExpressionRAII`, memory leak checking, and class-template-argument constant destruction.
- `Expr::EvaluateAsInitializer` evaluates variable initializers, using `VarDecl`, lifetime extension, full-expression cleanup, `CheckConstantExpression`, and `CheckMemoryLeaks`.
- `VarDecl::evaluateDestruction` validates constant destruction by copying the evaluated value or synthesizing default initialization.
- `CheckICE`, `CheckEvalInICE`, `ICEKind`, and `ICEDiag` implement pre-C++11 / C ICE classification rules, with detailed per-`StmtClass` handling.
- `EvaluateCPlusPlus11IntegralConstantExpr`, `isIntegerConstantExpr`, `getIntegerConstantExpr`, `isCXX98IntegralConstantExpr`, and `isCXX11ConstantExpr` bridge language-mode-specific integer/core constant-expression checks.
- `EvaluateWithSubstitution` builds a fake constexpr call context for evaluating expressions with substituted arguments and optional `this`.
- `isPotentialConstantExpr` and `isPotentialConstantExprUnevaluated` test whether functions or expressions could be constant-evaluable, fabricating call frames or object state where needed.
- `tryEvaluateObjectSize`, `tryEvaluateString`, `EvaluateCharRangeAsString`, and `tryEvaluateStrLen` implement constant folding helpers for object size and string/character ranges.
- `EvaluateBuiltinIsWithinLifetime` implements semantic checking for `__builtin_is_within_lifetime` / `std::is_within_lifetime` in constant contexts.

Key configuration/dependency points:

- Evaluation behavior depends heavily on `EvalInfo` flags: `InConstantContext`, `CheckingForUndefinedBehavior`, `CheckingPotentialConstantExpression`, and `EnableNewConstInterp`.
- The new constexpr interpreter is integrated through `Ctx.getInterpContext()` with methods such as `evaluate`, `evaluateAsInitializer`, `isPotentialConstantExpr`, `evaluateString`, `evaluateCharRange`, and `evaluateStrlen`.
- Language mode gates matter: `CPlusPlus`, `CPlusPlus11`, `C23`, and `C99` change initializer handling, integer constant expression rules, member access acceptance, and comma-expression behavior.
- AST dependencies include `Expr`, `VarDecl`, `FunctionDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CallExpr`, `CastExpr`, `BinaryOperator`, `UnaryOperator`, `InitListExpr`, `StringLiteral`, and many `StmtClass` variants.
- LLVM support types used visibly include `APValue`, `APSInt`, `APFloat`, `SmallVector`, `ArrayRef`, `StringRef`, `TimeTraceScope`, and `std::optional`.

Integration role:

- This code is the semantic boundary between AST clients and Clang’s constant evaluator. Sema and other AST users can ask whether an expression is foldable, a valid constant expression, an integer constant expression, a string, an object size, or has constant destruction.
- It also mediates between legacy evaluator implementation and the newer interpreter. Most public APIs check `Info.EnableNewConstInterp` and route to interpreter methods where supported.
- Cleanup/lifetime handling is central: full-expression scopes, temporary destruction, lifetime extension, parameter cleanup discarding, and memory-leak checks are part of observable correctness for C++ constant evaluation.

Risks and sharp edges:

- Side-effect policy is subtle. Many APIs evaluate with `IgnoreSideEffects` but later reject results through `hasUnacceptableSideEffect`, `Result.HasSideEffects`, or `Status.HasSideEffects`.
- Full-expression cleanup is mandatory in several paths; missed `FullExpressionRAII`, `Scope.destroy()`, or `discardCleanups()` handling can create incorrect constexpr behavior.
- ICE classification is rule-heavy and language-version-sensitive. Small changes in `CheckICE` can affect diagnostics and compatibility for C, C99, C23, C++98, and GNU extensions.
- Division/remainder ICE checks avoid evaluating undefined operations such as divide by zero or signed min divided by `-1`; this is an intentional guard against evaluator diagnostics during classification.
- String and char-range evaluation has bounds concerns noted by FIXME: `EvaluateCharRangeAsStringImpl` converts size with `getZExtValue()` and only lightly guards excessive sizes.
- `EvaluateBuiltinIsWithinLifetime` has precise diagnostic-location behavior depending on whether the call originates from `std::is_within_lifetime`; changing it can affect user-facing diagnostics.

Study notes:

- Track each public `Expr::*` API by three questions: which `EvaluationMode` it uses, whether it sets `InConstantContext`, and whether it validates with `CheckConstantExpression` or only folds.
- Compare legacy and new-interpreter branches side by side; the public contract must remain equivalent even though implementation paths differ.
- `CheckICE` is best read as a decision table over `StmtClass`; many rejected nodes are rejected categorically before special cases for casts, calls, operators, conditionals, and references.
- Pay special attention to comments citing C++23 temporary destruction and C99 ICE rules; they explain why evaluation is not just value computation but also lifetime and rule conformance.
