# Research: sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp/chunk-f01861233ea6-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp/chunk-f01861233ea6-00002-of-00003_research.md` |
| 3 | 524288-769536 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp/chunk-f01861233ea6-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f01861233ea6-00001-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp` chunk 1/3

**Purpose:** Implements semantic analysis for major C++ declaration features in Clang Sema. This chunk covers default arguments, structured bindings, constexpr function validation, base-specifier handling, member declarations, constructor/member/base initializers, destructor-reference marking, abstract-class diagnostics, DLL/code segment attribute propagation, CUDA built-in surface/texture template checks, and the start of defaulted-function classification.

**Important symbols and flows:**

- `CheckDefaultArgumentVisitor`: walks default argument expressions and diagnoses forbidden uses: parameters, local variables, `this`, captures in lambdas, `co_await`, and `co_yield`.
- `Sema::ActOnParamDefaultArgument`, `ConvertParamDefaultArgument`, `SetParamDefaultArgument`, `CheckCXXDefaultArguments`, `MergeCXXFunctionDecl`: validate, convert, merge, and enforce redeclaration rules for C++ default arguments.
- Structured binding pipeline:
  - `ActOnDecompositionDeclarator`
  - `CheckCompleteDecompositionDeclaration`
  - `CheckBindingsCount`
  - `checkArrayDecomposition`, `checkVectorDecomposition`, `checkComplexDecomposition`
  - `isTupleLike`, `getTupleLikeElementType`, `checkTupleLikeDecomposition`
  - `checkMemberDecomposition`
- Constexpr validation:
  - `CheckConstexprFunctionDefinition`
  - `CheckConstexprFunctionBody`
  - `CheckConstexprFunctionStmt`
  - `CheckConstexprDeclStmt`
  - `CheckConstexprMissingReturn`
  - Handles C++11 through C++23 compatibility rules.
- Inheritance/base handling:
  - `CheckBaseSpecifier`
  - `AttachBaseSpecifiers`
  - `IsDerivedFrom`
  - `CheckDerivedToBaseConversion`
  - `BuildBasePathArray`
- Class member handling:
  - `ActOnCXXMemberDeclarator`
  - `CheckOverrideControl`
  - `DiagnoseAbsenceOfOverrideControl`
  - `CheckIfOverriddenFunctionIsMarkedFinal`
  - `CheckShadowInheritedFields`
- Constructor initializer handling:
  - `BuildMemInitializer`
  - `BuildMemberInitializer`
  - `BuildBaseInitializer`
  - `BuildDelegatingInitializer`
  - `ActOnMemInitializers`
  - `SetCtorInitializers`
  - `ActOnDefaultCtorInitializers`
- Implicit initializer helpers:
  - `BuildImplicitBaseInitializer`
  - `BuildImplicitMemberInitializer`
  - `CollectFieldInitializer`
  - `BaseAndFieldInfo`
- Diagnostics for construction hazards:
  - `UninitializedFieldVisitor`
  - `DiagnoseUninitializedFields`
  - redundant member/base initializer checks
  - initializer-order warning generation
- ABI / platform-relevant pieces:
  - DLL import/export propagation through classes and members via `checkClassLevelDLLAttribute`, `ReferenceDllExportedMembers`, `propagateDLLAttrToBaseClassTemplate`
  - MS ABI special cases for default constructor closures, inherited constructor export, ambiguous direct base compatibility, `code_seg`, and DLL attributes.
  - CUDA checks for device built-in surface/texture class templates.
- Abstract type diagnostics:
  - `isAbstractType`
  - `RequireNonAbstractType`
  - `DiagnoseAbstractType`
  - `CheckAbstractClassUsage`

**Dependencies:** This file is tightly coupled to Clang AST and Sema internals: `DeclCXX`, `ExprCXX`, `CXXInheritance`, `Initialization`, `Lookup`, `TemplateDeduction`, `SemaCUDA`, `SemaOpenMP`, diagnostics IDs, `ASTContext`, target ABI info, and LLVM ADTs. It uses many Sema services such as `Diag`, `LookupQualifiedName`, `RequireCompleteType`, `InitializationSequence`, `BuildCallExpr`, `CheckBaseClassAccess`, and `MarkFunctionReferenced`.

**Integration role:** This is a central semantic bridge between parsed C++ declarations and validated AST nodes. Parser actions call into `ActOn*` methods here, which then create or modify AST declarations, attach attributes, synthesize implicit initializers, perform lookup and overload-sensitive initialization, and issue diagnostics. Later compiler phases rely on these AST invariants, especially constructor initializer ordering, base path construction, default argument inheritance, structured binding bindings, and DLL export/import markings.

**Risks and sharp edges:**

- Many paths are language-version dependent; changing diagnostics or validity checks can regress C++11/14/17/20/23/26 compatibility behavior.
- Structured binding support is complex because it selects among array/vector/complex, tuple-like, and member decomposition paths with different lookup and access rules.
- Constructor initialization logic must preserve construction order, union active-member rules, implicit copy/move behavior, and destructor reference marking.
- MS ABI and DLL attribute propagation are highly target-sensitive and contain compatibility exceptions; small changes can affect symbol export/import and codegen expectations.
- Error recovery is pervasive via `RecoveryExpr`, invalid-decl marking, and delayed template handling. Removing recovery paths could cause cascaded diagnostics or invalid ASTs.
- The chunk ends mid-function at `Sema::getDefaultedFunctionKind`, so the defaulted-function classification logic is incomplete in this view.

**Study notes:**

- Read this chunk as semantic policy code, not just AST construction. Most functions encode specific standard paragraphs or ABI compatibility behavior.
- For default arguments, follow the sequence: parse action → type conversion → expression visitor checks → merge across redeclarations.
- For structured bindings, first understand `DecompositionDecl` and `BindingDecl`; then compare the three resolution strategies: array-like, tuple-like, and member decomposition.
- For constructors, distinguish “as-written” initializer lists from the final initializer list stored on the constructor; `SetCtorInitializers` reorders and fills implicit initializers.
- For ABI-sensitive work, focus on `checkClassLevelDLLAttribute`, `ReferenceDllExportedMembers`, and `propagateDLLAttrToBaseClassTemplate`. These directly influence emitted/imported entities.

### Chunk 2: `chunk-f01861233ea6-00002-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp`

This chunk implements major C++ semantic checks in Clang Sema around completed class definitions, defaulted special members, defaulted comparisons, namespace/using declarations, constructors/destructors/conversion functions, and ABI-relevant record properties.

Important symbols and flows:

- `DefineDefaultedFunction` dispatches defaulted function definition to either defaulted comparisons or implicit special member definitions.
- `canPassInRegisters` computes ABI argument-passing eligibility for class records, with special handling for old Clang/PS4 ABI, Microsoft Win64, trivial-for-call special members, and standard C++ `[class.temporary]` rules.
- `Sema::CheckCompletedCXXClass` is the central post-class-definition hook. It checks abstract class usage, uninitialized reference/const members, member-name conflicts with the class name, virtual destructor warnings, `final` misuse, `trivial_abi`, vtable pointer authentication attributes, defaulted member validity, hidden virtuals, override-control consistency, `ms_struct` ABI warnings, DLL/code segment attributes, register passing restrictions, callee-destroyed params, forced vtable emission, CUDA builtin class templates, and type-aware allocator pairs.
- `CheckExplicitlyDefaultedSpecialMember` validates explicit `= default` special members: parameter counts, variadic-ness, return/object parameter type, cv/ref mismatches, `constexpr` eligibility, implicit exception specs, deletion behavior, and C++20 type-mismatch-as-deletion rules.
- `DefaultedComparisonVisitor`, `DefaultedComparisonAnalyzer`, and `DefaultedComparisonSynthesizer` form a two-phase implementation for defaulted `==`, `<=>`, `!=`, and relational operators: analyze subobjects for deletion/constexpr/category deduction, then synthesize the function body.
- `ComputeDefaultedComparisonExceptionSpec` and `computeImplicitExceptionSpec` derive implicit exception specs by analyzing or temporarily synthesizing defaulted bodies.
- `SpecialMemberVisitor` and `SpecialMemberDeletionInfo` implement deletion rules for special members based on bases, fields, unions, Objective-C ownership, pointer authentication, inaccessible/deleted/ambiguous subobject operations, const/reference members, lambdas, CUDA target inference, and virtual destructor deallocation lookup.
- `SpecialMemberIsTrivial`, `findTrivialSpecialMember`, and related helpers compute and diagnose triviality of defaulted special members, including ABI compatibility behavior and `trivial_abi`.
- `FindHiddenVirtualMethods`, `DiagnoseHiddenVirtualMethods`, and helpers support `-Woverloaded-virtual`.
- `checkIllFormedTrivialABIStruct` removes invalid `trivial_abi` attributes when records have polymorphism, virtual bases, non-register-passable bases/fields, weak ObjC fields, address-discriminated pointer auth, or no non-deleted copy/move constructor.
- `ActOnFinishCXXMemberSpecification` finalizes fields, then calls `CheckCompletedCXXClass`.
- `AddImplicitlyDeclaredMembersToClass` decides when to eagerly declare implicit constructors, assignment operators, destructors, and implicit `operator==` for defaulted `<=>`.
- Constructor/destructor/conversion-function declarator checkers enforce C++ grammar and semantic restrictions, rebuild corrected function types for recovery, and emit diagnostics/fix-its.
- Namespace and using-declaration handling includes namespace creation/reopening, anonymous namespace implicit using directives, `std` namespace special handling, `using namespace` lookup/typo recovery, using-shadow declaration construction, `using enum`, inheriting constructors, and conflict checks.

Key dependencies visible in the chunk:

- Clang AST/Sema types: `Sema`, `CXXRecordDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `FunctionDecl`, `FieldDecl`, `FriendDecl`, `UsingDecl`, `UsingShadowDecl`, `NamespaceDecl`, `LookupResult`, `OverloadCandidateSet`, `QualType`, `FunctionProtoType`.
- LLVM containers/utilities: `SmallVector`, `SmallDenseMap`, `SmallDenseSet`, `DenseMap`, `PointerUnion`, `APInt`, `function_ref`.
- Target/ABI inputs: `TargetInfo::CallingConvKind`, target triple checks, Microsoft ABI behavior, CXX ABI destruction order, vector deleting destructor support.
- Language options: C++11/14/20/23, MSVC compatibility, CUDA, ObjC ARC, Clang ABI compatibility, `ForceEmitVTables`.
- Diagnostics and recovery infrastructure: `Diag`, `PartialDiagnostic`, `FixItHint`, `NoteDeletedFunction`, typo correction callbacks, `RequireCompleteType`.

Integration role:

This code sits on the semantic-analysis path after parsing C++ class and namespace constructs. It converts parsed declarations into semantically complete AST state: special members are declared, validated, deleted, made trivial/nontrivial, given exception specs, or synthesized; comparison operators are checked and generated; ABI-relevant record flags are finalized for CodeGen; and name lookup structures for namespaces and using declarations are updated.

Risks and sharp edges:

- ABI behavior is highly conditional. `canPassInRegisters`, `trivial_abi`, Microsoft ABI paths, old Clang ABI compatibility, and callee destruction flags directly affect calling convention and binary compatibility.
- Defaulted comparison synthesis performs overload resolution and may build temporary bodies for exception-spec analysis; bugs here can cause wrong deletion, wrong `constexpr`, wrong return category, or accidental reference marking.
- Special member deletion/triviality logic depends on many C++ standard-version rules and extension modes. Small changes can regress diagnostics, overload resolution, or implicit member generation.
- Recovery paths mutate function types after diagnostics, so later Sema phases depend on these corrected types being coherent.
- Using-declaration conflict handling is subtle because it interacts with shadow decls, inherited constructors, dependent scopes, injected-class-names, tags vs non-tags, and `using_if_exists`.

Study notes:

Read this chunk as several connected subsystems rather than one linear feature. The main lifecycle is: parse class members, finish the class with `CheckCompletedCXXClass`, finalize defaulted/deleted/trivial/ABI properties, then later synthesize defaulted bodies or exception specs on demand. For ABI work, focus on `canPassInRegisters`, `checkIllFormedTrivialABIStruct`, `SpecialMemberIsTrivial`, and `CheckDestructor`. For C++20 comparisons, focus on the analyzer/synthesizer pair and how unqualified operator lookup is cached in `DefaultedOrDeletedFunctionInfo`.

### Chunk 3: `chunk-f01861233ea6-00003-of-00003`

## `sources/llvm-project/clang/lib/Sema/SemaDeclCXX.cpp`

Partial chunk of Clang C++ semantic analysis implementation. This slice handles many C++ declaration-time semantics: using declarations, aliases, implicit special members, overloaded operators, literal operators, linkage specs, exception declarations, static assertions, friends, deleted/defaulted functions, vtable use, and related ABI-sensitive checks.

**Purpose**

This code builds and validates C++ declarations after parsing, producing AST nodes, diagnostics, fix-its, implicit declarations, and synthesized function bodies. Much of it implements standard rules for C++ special members, constructors/destructors, assignment operators, operator overloads, `static_assert`, `friend`, exception specs, and ABI hooks.

**Important Symbols And Behavior**

- `CheckUsingDeclRedeclaration`, `CheckUsingDeclQualifier`: validate `using` declarations, including dependent qualifiers, class-member restrictions, base-class requirements, C++20 enumerator relaxations, and compatibility warnings.
- `ActOnAliasDeclaration`, `ActOnNamespaceAliasDef`: create `TypeAliasDecl`, `TypeAliasTemplateDecl`, and `NamespaceAliasDecl`; perform redeclaration checks, template parameter validation, attribute handling, and scope insertion.
- `SpecialMemberExceptionSpecInfo` and `ComputeDefaultedSpecialMemberExceptionSpec`: visit bases/fields to compute implicit exception specifications for defaulted special members.
- `DeclaringSpecialMember`: RAII guard preventing recursive implicit special-member declaration and maintaining synthesis diagnostic context.
- `DeclareImplicit*` / `DefineImplicit*`: create and synthesize default constructor, destructor, copy/move constructor, copy/move assignment, and inherited constructors.
- `ExprBuilder` hierarchy plus `buildSingleCopyAssign*`: constructs AST expressions/statements for implicit copy/move assignment, including base/member assignment, array loops, and `__builtin_memcpy` optimization for trivially copyable arrays.
- `DefineImplicitLambdaToFunctionPointerConversion`, `DefineImplicitLambdaToBlockPointerConversion`: synthesize lambda conversion function bodies.
- `BuildCXXConstructExpr`, `CompleteConstructorCall`: build constructor call ASTs, mark constructors referenced, handle inherited constructor shadows, elidable copy/move construction, CUDA call checks, default args, and call diagnostics.
- `FinalizeVarWithDestructor`: checks destructor availability/use, constexpr destruction, exit-time/global destructor warnings.
- `CheckOverloadedOperatorDeclaration`: validates overloaded operator declarations, including allocation/deallocation special cases, static operator rules, default args, arity, variadic restrictions, and postfix `++/--` parameter type.
- Operator new/delete helpers: `CheckOperatorNewDeleteTypes`, `BuildTypeAwareUsualDelete`, `IsPotentiallyTypeAwareOperatorNewOrDelete`, `IsPotentiallyDestroyingOperatorDelete`; cover type-aware allocation extensions, destroying delete, OpenCL address-space normalization, and usual deallocation rules.
- `CheckLiteralOperatorDeclaration`: validates user-defined literal operators and literal operator templates, including C++20 class NTTP forms and reserved suffix warnings.
- `ActOnStartLinkageSpecification`, `ActOnFinishLinkageSpecification`: create `LinkageSpecDecl`, handle `"C"` / `"C++"`, and attach declarations to the global module fragment under C++ modules.
- `BuildExceptionDeclaration`, `ActOnExceptionDeclarator`: validate catch parameters, incomplete types, rvalue references, variably modified types, ObjC restrictions, ARC lifetime, and copy/destruction requirements.
- `BuildStaticAssertDeclaration`, `EvaluateAsString`, `DiagnoseStaticAssertDetails`: evaluate static assert conditions/messages, including user-defined message objects with `size()` / `data()`, concept diagnostic drill-down, and expression value notes.
- `ActOnTemplatedFriendTag`, `ActOnFriendTypeDecl`, `ActOnFriendFunctionDecl`: implement friend type/function declarations, including template matching, local-class restrictions, qualified friend diagnostics, default argument rules, and unsupported templated-scope friends.
- `SetDeclDeleted`, `SetDeclDefaulted`, `SetFunctionBodyKind`: enforce `= delete` / `= default` rules, including first-declaration constraints, `main`, dll attrs, defaulted comparisons, and special-member checks.
- Override checks: `CheckOverridingFunctionAttributes`, `CheckExplicitObjectOverride`, `CheckOverridingFunctionReturnType` validate attributes, calling conventions, function effects, explicit object parameters, and covariant returns.
- Vtable logic: `MarkVTableUsed`, `DefineUsedVTables`, `MarkVirtualMembersReferenced`, `MarkVirtualMemberExceptionSpecsNeeded` manage delayed vtable emission/reference behavior, key functions, explicit instantiations, modules, Microsoft ABI destructor behavior, and weak-vtable warnings.
- Miscellaneous semantic checks include pure virtual specifiers, static member `this` misuse, delayed exception specs, MS property declarations, C++ condition declarations, delegating constructor cycles, and invented template parameters for abbreviated function templates.

**Dependencies And Integration**

This code is deeply integrated with Clang Sema and AST infrastructure:

- Uses `Sema`, `ASTContext`, `Scope`, `DeclContext`, `LookupResult`, `DeclarationNameInfo`, `TypeSourceInfo`, `QualType`, and many `Decl` / `Expr` / `Stmt` subclasses.
- Emits diagnostics through `Diag(...)` with many `diag::...` IDs and fix-it hints.
- Depends on language options such as `CPlusPlus11/20/23`, `CPlusPlusModules`, `CUDA`, `OpenMP`, `HLSL`, `OpenCLCPlusPlus`, `ObjC`, and `ObjCAutoRefCount`.
- Interacts with ABI behavior through target C++ ABI checks, Microsoft ABI destructor/vtable handling, `TrivialABIAttr`, calling conventions, vtable emission, and function effects.
- Notifies external systems via `ASTMutationListener` and `Consumer.HandleVTable`.
- Uses LLVM utilities such as `SmallVector`, `DenseMap`, `APSInt`, `APInt`, `raw_svector_ostream`, and range helpers.

**Risks**

- Special-member synthesis is highly stateful: recursion guards, delayed exception specs, invalid-decl recovery, scope insertion, and AST mutation notifications must stay consistent.
- ABI-sensitive logic appears in destructor variants, vtable emission, `TrivialABI`, calling conventions, OpenCL address spaces, Microsoft ABI delete lookup, and type-aware allocation.
- Template and dependent-context handling is fragile: many checks are intentionally deferred or relaxed until instantiation.
- Copy/move assignment body synthesis manually builds AST expressions; incorrect value category, qualifier, address-space, or explicit-object handling can produce wrong semantics.
- Diagnostics and fix-its are standard-version-sensitive; changes must preserve C++03/11/20/23/26 compatibility behavior shown here.
- Static assert message evaluation depends on constexpr evaluation of user-provided `size()` / `data()`; error-vs-warning behavior is configurable via `ErrorOnInvalidMessage`.
- Vtable use tracking can grow while processing; code deliberately uses index-based iteration. Reordering or eager processing could change emission behavior.

**Study Notes**

Read this chunk as a central bridge between parsed C++ declarations and completed semantic AST. The recurring pattern is: validate standard rules, recover if possible, create or adjust AST nodes, insert into scope/context, mark referenced/used, and delay checks when templates or incomplete classes require it.

For compiler/ABI study, focus especially on implicit special-member declaration/definition, assignment synthesis, destructor/vtable handling, and operator new/delete validation. These paths directly affect generated functions, linkage, diagnostics, and ABI-visible behavior.
