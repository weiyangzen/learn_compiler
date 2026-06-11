# Research: sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp/chunk-0b5a87e38d89-00001-of-00002_research.md` |
| 2 | 262144-335418 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp/chunk-0b5a87e38d89-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0b5a87e38d89-00001-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp`

**Purpose:** This chunk implements a large part of Clang’s semantic analysis for C++ expressions. The visible code covers constructor/destructor name lookup, `typeid`, `__uuidof`, `throw`, `this`, functional-style construction, `new`/`delete`, allocation/deallocation overload resolution, conditional expressions, pointer-to-member operators, and implicit conversion application.

**Important symbols and behavior:**
- `Sema::getConstructorName`, `getDestructorName`, `getDestructorTypeForDecltype`: resolve special member names, including dependent contexts, qualified destructor lookup, pseudo-destructor/member-access cases, diagnostics, and extension compatibility paths.
- `Sema::ActOnCXXTypeid` / `BuildCXXTypeId`: validates RTTI availability, `std::type_info`, complete class types, polymorphic glvalue evaluation, VTable marking, and side-effect diagnostics.
- `Sema::ActOnCXXUuidof` / `BuildCXXUuidof`: Microsoft `__uuidof` support; extracts `UuidAttr` from records and template arguments, handles null pointer GUID.
- `Sema::ActOnCXXThrow`, `BuildCXXThrow`, `CheckCXXThrowOperand`: validates exception operands, performs move/copy initialization, checks incomplete/abstract/sizeless/WebAssembly types, marks destructors/vtables/copy ctors, and handles ABI-specific exception metadata/alignment.
- `getCurrentThisType`, `CheckCXXThisCapture`, `ActOnCXXThis`, `MarkThisReferenced`: computes `this` type, including lambda capture rules, explicit object member functions, HLSL differences, and dependent lambda cases.
- `BuildCXXTypeConstructExpr`: handles functional-style construction, CTAD/`auto` deduction, dependent unresolved constructs, value/list/direct initialization, `void{}` handling, HLSL constructor quirks.
- Allocation/deallocation core:
  - `ActOnCXXNew`, `BuildCXXNew`, `FindAllocationFunctions`
  - `DeclareGlobalNewDelete`, `DeclareGlobalAllocationFunction`
  - `FindUsualDeallocationFunction`, `FindDeallocationFunction`
  - helpers such as `UsualDeallocFnInfo`, `resolveAllocationOverload`, `resolveDeallocationOverload`
  These implement standard and extension semantics for `operator new/delete`, array sizes, placement forms, aligned/sized/type-aware allocation, CUDA preferences, OpenCL restrictions, MSVC/Itanium ABI behavior, global implicit declarations, and cleanup delete matching.
- `MismatchingNewDeleteDetector`: local analysis for warnings when `new`/`delete` array forms mismatch, including deferred member-initializer analysis.
- `ActOnCXXDelete`: validates delete operand conversions, pointee completeness, destructor access/use, virtual destructor warnings, array delete sizing, global/class deallocation lookup, and mismatch diagnostics.
- `BuiltinOperatorNewDeleteOverloaded`: resolves `__builtin_operator_new/delete` to usual replaceable global allocation functions.
- `CheckCXXBooleanCondition`, `CheckConditionVariable`: condition-variable and bool conversion checking, including `if constexpr`.
- `PerformImplicitConversion`: applies standard and user-defined conversion sequences, including atomic conversions, overload resolution of function references, pointer/member-pointer conversions, vector/matrix/HLSL conversions, ObjC ARC checks, fixed-point, complex, boolean, qualification, and nullable diagnostics.
- `CheckPointerToMemberOperands`, `CXXCheckConditionalOperands`, `FindCompositePointerType`: validates `.*`/`->*`, C++ conditional operator rules, vector conditional extension, class unification, composite pointer/member-pointer type formation. The chunk ends mid-implementation of `FindCompositePointerType`.

**Dependencies and integration:**
- Uses Clang AST/Sema infrastructure heavily: `ASTContext`, `QualType`, `Expr`, `Decl`, `LookupResult`, `InitializationSequence`, `InitializedEntity`, `OverloadCandidateSet`, `CXXRecordDecl`, `CXXMethodDecl`, `CXXNewExpr`, `CXXDeleteExpr`, diagnostics, fix-its, and source ranges.
- Integrates target/language-specific subsystems: CUDA (`SemaCUDA`), HLSL, OpenMP/OpenACC, ObjC ARC, PPC MMA, WebAssembly reference/table types, Microsoft and Itanium C++ ABIs.
- Allocation logic feeds later CodeGen/ABI behavior by marking selected allocation/deallocation functions, constructors, destructors, vtables, vector deleting destructors, and exception copy constructors as referenced.
- Diagnostics are central: many paths both enforce standard rules and preserve compatibility with MSVC/GCC/older Clang via extensions or warnings.

**Configuration-sensitive behavior:**
- Language options materially alter semantics: `CPlusPlus11/14/17/20/23/26`, `RTTI`, `RTTIData`, `Exceptions`, `CUDA`, `OpenCLCPlusPlus`, `ObjCAutoRefCount`, `HLSL`, `AlignedAllocation`, `SizedDeallocation`, `AssumeNothrowExceptionDtor`, `MSVCCompat`, modules, and global allocation visibility.
- ABI/target checks affect exception object alignment, catchable-type metadata, vector deleting destructors, SPIR-V CUDA host calling convention, and OpenMP GPU throw behavior.

**Risks and maintenance notes:**
- `new`/`delete` overload resolution is high-risk: it mutates implicit parameter flags, has type-aware/aligned/sized fallback rules, CUDA filtering, placement cleanup matching, and ABI-specific diagnostics.
- Destructor lookup intentionally accepts non-standard cases for compatibility; changes here can alter longstanding diagnostics and accepted code.
- Lambda `this` handling spans `FunctionScopes` and `DeclContext`; generic lambda instantiation paths are subtle and easy to regress.
- Conversion code is broad and shared; changes to `PerformImplicitConversion` can affect overload resolution, diagnostics, AST shape, CodeGen expectations, and non-C++ language extensions.
- Several comments flag unresolved standard defects or FIXME areas, especially destructor lookup, array new constant folding, delete completeness with modules, and conditional/reference compatibility.

**Study notes:**
- Read this file as semantic “policy” code: it decides whether syntax is valid, which declarations are selected, which implicit AST nodes are inserted, and which functions must be marked used.
- For allocation work, trace `ActOnCXXNew` → `BuildCXXNew` → `FindAllocationFunctions` → overload/deallocation helpers, then compare with `ActOnCXXDelete`.
- For conversion behavior, distinguish conversion *ranking* elsewhere from conversion *application* here in `PerformImplicitConversion`.
- The visible chunk is partial; `FindCompositePointerType` continues beyond the provided text, so composite pointer behavior is only partially visible here.

### Chunk 2: `chunk-0b5a87e38d89-00002-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp`

**Purpose:**  
This chunk implements C++ semantic analysis for expression cleanup, temporary binding, member access, pseudo-destructor expressions, `noexcept`, discarded-value conversions, lambda capture finalization, Microsoft `__if_exists`, and C++20 requires-expression requirements.

**Important symbols / behavior:**

- Composite pointer type logic rebuilds common pointer/array/member-pointer types, including:
  - C++20 array-bound unification.
  - Objective-C object pointer / `void *` top-level compatibility.
  - pointer-to-member base/derived handling.
  - function pointer merging for `noexcept`, `noreturn`, and `CFIUncheckedCallee`.
  - optional operand conversion via `InitializationSequence`.

- `Sema::MaybeBindToTemporary`
  - Wraps non-glvalue C++ record/array prvalues in `CXXBindTemporaryExpr`.
  - Handles ARC retain/reclaim casts for Objective-C retainable return values.
  - Marks cleanups for non-trivial C structs and non-trivial C++ destructors.
  - Delays destructor checks for `decltype`.

- `MaybeCreateExprWithCleanups` / `MaybeCreateStmtWithCleanups`
  - Wrap expressions in `ExprWithCleanups` when semantic analysis recorded needed cleanups.
  - Statement cleanup support is currently implemented through a `StmtExpr` wrapper.

- `Sema::ActOnDecltypeExpression`
  - Applies special `decltype` rules that suppress top-level temporary introduction for certain call expressions.
  - Rebuilds parens/comma expressions when stripping delayed temporary binds.
  - Later validates delayed call return types and destructors unless in MSVC compatibility mode.

- Member access:
  - `noteOperatorArrows` reports bounded diagnostic notes for recursive `operator->`.
  - `ActOnStartCXXMemberReference` resolves `.` / `->` base object type, applies overloaded `operator->`, detects recursion/depth overflow, handles dependent types and Objective-C object pointers, and requires complete class types where needed.
  - `CheckArrow` is specialized for pseudo-destructor handling and may recover `p->` to `p.` diagnostics.

- Pseudo-destructors:
  - `BuildPseudoDestructorExpr` validates scalar/vector/matrix/object compatibility, ARC lifetime qualifiers, scope-type consistency, and constructs `CXXPseudoDestructorExpr`.
  - `ActOnPseudoDestructorExpr` overloads resolve identifier/template-id destructor names or decltype / pack-indexing type spellings.

- `BuildCXXNoexceptExpr`
  - Checks placeholder and unevaluated operand semantics.
  - Warns on side effects in unevaluated context outside dependent instantiation.
  - Builds `CXXNoexceptExpr` using `canThrow`.

- Discarded-value / full-expression handling:
  - `IgnoredValueConversions` applies C/C++ discarded-value rules, volatile handling, lifetime-extension materialization, function/array/lvalue conversions, and incomplete-type checks.
  - `ActOnFinishFullExpr` diagnoses unused results, unexpanded packs, completes expression checks, performs lambda potential-capture propagation, and wraps cleanups.

- Lambda capture support:
  - `VariableCanNeverBeAConstantExpression` helps decide if potential captures must become odr-uses.
  - `CheckIfAnyEnclosingLambdasMustCaptureAnyPotentialCaptures` propagates nested lambda captures through enclosing capture-capable lambdas and diagnoses uncapturable variables early.

- Microsoft extension:
  - `CheckMicrosoftIfExistsSymbol` performs lookup for `__if_exists` / `__if_not_exists`, returning exists / does-not-exist / dependent / error.

- Concepts / requires expressions:
  - `ActOnSimpleRequirement`, `ActOnTypeRequirement`, `ActOnCompoundRequirement`, `ActOnNestedRequirement`.
  - `BuildExprRequirement` computes requirement satisfaction, including `noexcept`, substitution failure, and return-type constraint satisfaction.
  - `ActOnStartRequiresExpr`, `ActOnFinishRequiresExpr`, `ActOnRequiresExpr` manage `RequiresExprBodyDecl`, local parameters, invalid defaults, explicit object parameters, and pack diagnostics.

**Dependencies visible in chunk:**

- AST node classes: `Expr`, `CallExpr`, `CXXBindTemporaryExpr`, `ExprWithCleanups`, `CXXPseudoDestructorExpr`, `CXXNoexceptExpr`, `RequiresExpr`, `StmtExpr`, `CompoundStmt`.
- Type system APIs: `QualType`, `ASTContext`, `PointerType`, `MemberPointerType`, `FunctionProtoType`, `ArrayType`, `ObjCObjectPointerType`, `CXXRecordDecl`.
- Semantic machinery: `InitializationSequence`, `InitializedEntity`, `LookupResult`, `CheckPlaceholderExpr`, `CheckUnevaluatedOperand`, `RequireCompleteType`, `LookupDestructor`, `DiagnoseUseOfDecl`, `CheckConstraintSatisfaction`.
- LLVM utilities: `SmallVector`, `ArrayRef`, `DenseMap`, `SmallPtrSet`, `reverse`.
- Language-option gates: C++ mode/version, ARC, ObjC runtime empty collections, MSVC compatibility, debugger casting, arrow recursion depth.

**Integration role:**

This chunk is central expression-sema glue. It sits between parser actions and AST construction, enforcing standard C++ rules while creating AST nodes with cleanup, lifetime, overload, constraint, and diagnostic metadata. Later compiler stages depend on these annotations for correct destruction, ARC ownership, unevaluated-expression behavior, code generation, and constraint diagnostics.

**Risks / sharp edges:**

- Cleanup state is global-ish through current evaluation context; missed or extra `Cleanup.setExprNeedsCleanups(true)` changes AST shape and destruction behavior.
- `decltype` handling intentionally delays some checks, so changes must preserve top-level bind stripping and delayed destructor/call validation.
- `operator->` recursion has both depth and cycle checks; diagnostics depend on keeping `OperatorArrows` accurate.
- Pseudo-destructor recovery mutates `ObjectType`, `OpKind`, and destructed type info after diagnostics; incorrect recovery can cascade misleading errors.
- Concept requirement satisfaction uses substitution under `SFINAETrap`; preserving dependent vs failed vs unsatisfied states is important for template diagnostics.
- Objective-C ARC paths mix C++ temporary logic with ownership casts; return-family and empty collection special cases are intentionally narrow.

**Study notes:**

- Read this chunk as several semantic “finishers”: member access start, pseudo-destructor construction, full-expression completion, and requires-expression construction.
- Track the distinction between immediate validation and delayed validation, especially for `decltype`, templates, and requires expressions.
- Many functions recover after diagnostics by constructing plausible AST nodes; this supports continued parsing and better follow-on diagnostics.
- The code repeatedly separates dependent cases from concrete cases. Dependent expressions usually preserve structure for instantiation-time checking instead of issuing hard errors immediately.
