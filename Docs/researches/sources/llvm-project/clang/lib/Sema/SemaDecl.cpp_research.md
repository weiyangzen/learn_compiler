# Research: sources/llvm-project/clang/lib/Sema/SemaDecl.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDecl.cpp/chunk-4f822450fcd6-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDecl.cpp/chunk-4f822450fcd6-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDecl.cpp/chunk-4f822450fcd6-00003-of-00004_research.md` |
| 4 | 786432-860090 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaDecl.cpp/chunk-4f822450fcd6-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4f822450fcd6-00001-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial view of Clang declaration semantic analysis, covering the front half of declaration handling: type-name lookup/classification, scope and declaration-context maintenance, redeclaration merging, attribute inheritance, unused-declaration diagnostics, builtin declaration creation, anonymous record injection, and the start of declarator handling.

**Purpose and Integration Role**

This file is central to Clang Sema’s declaration pipeline. It connects parser-level constructs such as `DeclSpec`, `Declarator`, `Scope`, `CXXScopeSpec`, and `UnqualifiedId` to AST declarations and types. It also enforces C/C++/ObjC/HLSL/OpenMP/SYCL/module language rules during lookup, declaration creation, redeclaration, and attribute merging.

The visible code integrates heavily with:

- AST declarations/types: `Decl`, `NamedDecl`, `TypeDecl`, `FunctionDecl`, `VarDecl`, `TagDecl`, `CXXRecordDecl`, `ObjCInterfaceDecl`.
- Sema lookup and parser abstractions: `LookupResult`, `Scope`, `DeclSpec`, `Declarator`, `ParsedType`, `TypeLocBuilder`.
- Diagnostics and recovery: typo correction, fix-its, missing `typename`, redeclaration notes, unused warnings.
- Language/target feature handlers: CUDA, HLSL, ObjC, OpenMP, SYCL, Swift, Wasm, AMDGPU, ARM, RISCV, PPC.
- ABI-relevant state: calling conventions, `abi_tag`, asm labels, mangling numbers, MSVC mangling compatibility, `regparm`, `pass_object_size`, function effects.

**Important Symbols and Behavior**

`Sema::getTypeName` performs type-name lookup and recovery. It handles qualified/unqualified lookup, dependent nested-name-specifiers, implicit `typename`, MSVC dependent-base recovery, Objective-C interfaces, HLSL template shorthand, class template argument deduction contexts, and typo correction through `TypeNameValidatorCCC`.

`Sema::ClassifyName` classifies identifiers before parsing decisions: type, non-type, overload set, template, concept, dependent non-type, undeclared ADL-only call, or unknown. It includes C implicit function declaration behavior, C++20 assumed template names, Objective-C ivar lookup, C missing tag-name recovery, and template-name filtering.

`PushDeclContext`, `PopDeclContext`, `EnterDeclaratorContext`, `ExitDeclaratorContext`, `EnterTemplatedContext`, and function reentry helpers maintain `CurContext` and scope entities. These are critical invariants for lookup correctness.

`PushOnScopeChains` inserts declarations into the current semantic context, `Scope`, and `IdResolver`. It contains important exceptions for C++ out-of-line definitions, template specializations, local labels, anonymous using-enum declarations, and reserved identifier warnings.

`CheckRedeclarationModuleOwnership`, `CheckRedeclarationExported`, `CheckRedeclarationInModule`, and `IsRedefinitionInModule` enforce C++ module ownership/export rules. They special-case friends, implicit instantiations, private modules, implementation units, partitions, header-like modules, and global module behavior.

`MergeTypedefNameDecl`, `isIncompatibleTypedef`, and `filterNonConflictingPreviousTypedefDecls` validate typedef redeclarations, Objective-C builtin typedef redefinitions, anonymous-tag typedef linkage naming, and module visibility interactions.

`mergeDeclAttributes` and helpers implement attribute inheritance and redeclaration validation. Visible logic covers `UsedAttr`, `RetainAttr`, `ConstInitAttr`, asm labels, `AbiTagAttr`, section/code segment attributes, availability, visibility, DLL import/export, format attributes, Swift names, Wasm import attributes, HLSL attributes, OpenACC routine attributes, alignment attributes, and post-definition attribute restrictions.

`MergeFunctionDecl` is a major redeclaration compatibility routine. It checks old/new declaration kind, using-declaration conflicts, inline namespace context adjustment, builtin redeclaration rules, storage class conflicts, module rules, overloadable mismatches, SME attribute compatibility, calling convention inheritance or rejection, noreturn/regparm/result/no-caller-saved merging, CFI unchecked callee propagation, inline/gnu_inline undefined-use state, `pass_object_size`, function effects, C++ return type and exception spec compatibility, member redeclaration rules, language linkage, HLSL parameter ABI, C prototype/K&R compatibility, and diagnostics for conflicting types.

`MergeVarDeclTypes` and `MergeVarDecl` handle variable redeclarations: template compatibility, static data member duplicates, attribute merge, weak import warnings, storage/linkage conflicts, module checks, type merging, tentative definition compatibility, inline variable rules, TLS kind mismatches, redefinition checks, language linkage, previous-decl chaining, access inheritance, and implicit inline propagation.

`ShouldWarnIfUnusedFileScopedDecl`, `DiagnoseUnusedDecl`, `DiagnoseUnusedButSetDecl`, and `ActOnPopScope` implement unused diagnostics. `ActOnPopScope` gathers diagnostics in deterministic source-location order before emitting.

`CreateBuiltin` and `LazilyCreateBuiltin` synthesize builtin function declarations, including C linkage wrapping in C++, builtin attributes, parameter declarations, required-header diagnostics, and insertion into TU scope.

`ParsedFreeStandingDeclSpec` handles declarations with a decl-specifier but no declarator, including tag declarations, anonymous records, friend type declarations, misplaced `constexpr`/`inline`/storage/type qualifiers, ignored attributes on tag decl-specifiers, and no-declarator diagnostics.

`BuildAnonymousStructOrUnion`, `BuildMicrosoftCAnonymousStruct`, and `InjectAnonymousStructOrUnionMembers` create implicit field/variable declarations for anonymous records and inject indirect fields into the owner context/scope. They enforce C/C++ anonymous union/struct restrictions, access rules, non-trivial field checks, duplicate default member initializer checks, and redeclaration conflicts.

`GetNameFromUnqualifiedId` maps parser `UnqualifiedId` forms to `DeclarationNameInfo`, including identifiers, deduction guides, operators, literal operators, conversion functions, constructors, destructors, and template-ids.

`ActOnDeclarator` and the beginning of `HandleDeclarator` start the parser-to-AST declaration path. The visible portion handles OpenMP declare-variant binding, ObjC container top-level marking, decomposition declarators, missing identifiers, unexpanded packs, and qualified declaration-context computation before the chunk ends.

**Dependencies and Configuration Gates**

The code is highly controlled by `LangOpts`: `CPlusPlus`, `CPlusPlus17`, `CPlusPlus20`, `C23`, `C99`, `C11`, `MSVCCompat`, `MicrosoftExt`, `ObjC`, `HLSL`, `CUDA`, `OpenMP`, modules, GNU inline mode, and implicit function support.

Target/ABI-sensitive logic appears in calling convention merging, `regparm`, SME call conversion, WebAssembly import attributes, MSVC mangling numbering, asm labels, `abi_tag`, function effects, and HLSL parameter ABI checks.

Diagnostics rely on `diag::*`, `FixItHint`, `PartialDiagnostic`, `SourceManager`, `Lexer`, and header search metadata.

**Risks and Sharp Edges**

Scope/context handling is fragile. `CurContext`, `Scope::Entity`, `Scope::LookupEntity`, and `IdResolver` must stay synchronized, especially for out-of-line definitions, local classes, template parameter scopes, and incremental processing.

Redeclaration merging has many language-mode exceptions. Small changes can regress C vs C++, MSVC compatibility, modules, Objective-C, HLSL, SYCL, or GNU C behavior.

Attribute merging is ABI-sensitive. Incorrect inheritance or late rejection can affect symbol names, calling conventions, code generation sections, availability, or runtime linkage.

Module ownership logic is subtle and visibly incomplete for some header-like module scenarios, per FIXME comments.

Anonymous struct/union injection mutates both semantic context and lookup scope by creating `IndirectFieldDecl`s. Bugs here can cause bad lookup, duplicate diagnostics, or invalid AST chains.

Unused diagnostics intentionally defer and sort output. Changing collection/removal order may affect deterministic diagnostics.

**Study Notes**

Read this chunk as the declaration semantic “hub”: lookup/classification first, then scope insertion, then redeclaration/attribute/type merging, then declaration-specifier and anonymous-record construction.

For ABI or binary-tooling study, focus on `mergeDeclAttributes`, `MergeFunctionDecl`, `MergeVarDecl`, `handleTagNumbering`, asm label checks, `AbiTagAttr`, calling convention merging, MSVC mangling number selection, and `pass_object_size` validation.

For parser/Sema integration, trace `ActOnDeclarator -> HandleDeclarator`, `GetNameForDeclarator`, `ParsedFreeStandingDeclSpec`, and `ClassifyName`.

For diagnostics behavior, study how lookup failures prefer recovery paths before emitting errors: typo correction, missing tag keywords, missing `typename`, dependent-base recovery, builtin synthesis, and deterministic scope-pop diagnostics.

### Chunk 2: `chunk-4f822450fcd6-00002-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial chunk covers Clang semantic analysis for declarations, especially typedefs, variables, functions, redeclarations, attributes, linkage, target-language rules, and diagnostics.

**Purpose**
- Builds and validates `NamedDecl` objects from parser `Declarator`s.
- Routes declarations into typedef, variable, or function handling after type construction and prior lookup.
- Performs semantic checks for C/C++, OpenCL, CUDA/HIP, HLSL, SYCL, OpenMP, WebAssembly, MS ABI, DLL attributes, and target multiversioning.
- Merges declarations with prior declarations and reports invalid redeclarations, shadowing, linkage conflicts, and ABI-sensitive issues.

**Important Symbols**
- `ActOnTypedefDeclarator`, `ActOnTypedefNameDecl`: create typedef declarations, handle attributes, variably modified types, redeclaration merging, notable typedefs like `FILE`, `jmp_buf`, `float_t`.
- `ActOnVariableDeclarator`: central variable declaration builder. Handles storage class, templates, decompositions, local externs, TLS, constexpr/constinit, asm labels, pragmas, CUDA/OpenCL/HLSL/OpenACC hooks, shadowing, extern C registration, static-local mangling, DLL redeclaration checks.
- `CheckVariableDeclarationType`, `CheckVariableDeclaration`: validate variable type legality and merge prior declarations.
- `ActOnFunctionDeclarator`: central function declaration builder. Handles function templates/specializations, friends, member functions, virtual/explicit/constexpr/defaulted/deleted rules, parameters, attributes, OpenCL kernels, CUDA config functions, builtins, pragmas, redeclarations.
- `CreateNewFunctionDecl`: creates the specific `FunctionDecl` subclass: `FunctionDecl`, `CXXMethodDecl`, `CXXConstructorDecl`, `CXXDestructorDecl`, `CXXConversionDecl`, `CXXDeductionGuideDecl`.
- `CheckFunctionDeclaration`: validates and merges function declarations, overloads, extern C conflicts, multiversioning, constructors/destructors/operators, CUDA overloads, default arguments, exception-spec ABI compatibility warnings.
- `TryToFixInvalidVariablyModifiedType*`: folds some invalid VLA forms into constant arrays for GCC compatibility, preserving type source locations.
- `RegisterLocallyScopedExternCDecl`, `findLocallyScopedExternCDecl`, `checkForConflictWithNonVisibleExternC`: maintain cross-scope extern C declaration identity/conflict rules.
- `CheckShadow`, `DiagnoseShadowingLambdaDecls`, `CheckShadowingDeclModification`: implement `-Wshadow` behavior, including lambda capture and constructor-parameter field-shadow cases.
- `CheckMultiVersionFunction` and helpers: enforce target/cpu multiversioning compatibility, duplicate detection, allowed attributes, and target feature validation.
- `CheckMain`, `CheckMSVCRTEntryPoint`: validate hosted entry points and normalize calling conventions/implicit return behavior.

**Dependencies And Configuration**
- Heavily depends on Clang AST/Sema types: `ASTContext`, `DeclContext`, `Scope`, `Declarator`, `DeclSpec`, `LookupResult`, `QualType`, `TypeSourceInfo`, `FunctionProtoType`, `VarDecl`, `FunctionDecl`, `TemplateParameterList`.
- Diagnostics are table-driven through `diag::...` IDs and often include fix-its.
- Behavior is gated by `LangOpts`: `CPlusPlus`, `CPlusPlus11/14/17/20`, `C23`, `OpenCL`, `CUDA`, `HIP`, `HLSL`, `SYCLIsDevice`, `OpenMP`, `ObjCAutoRefCount`, `MSVCCompat`, target-device modes.
- Target behavior depends on `TargetInfo`, triples, ABI, feature maps, address spaces, TLS support, register validation, multiversion feature validation.
- Integrates with subsystem delegates: `OpenMP()`, `OpenACC()`, `HLSL()`, `CUDA()`, `SYCL()`, `ARM()`, `RISCV()`, `PPC()`, `ObjC()`.

**Integration Role**
- This chunk sits on the parser-to-AST boundary: it converts parsed declarators into semantically checked AST declarations.
- It also establishes redeclaration chains, overload sets, template ownership, lexical vs semantic contexts, scope-chain insertion decisions, and special AST context references.
- Attribute processing is intentionally interleaved with declaration creation and merging because linkage, visibility, ABI, and target behavior depend on final attributes.
- Several later compiler phases rely on state set here: invalid-decl flags, `BuiltinAttr`, CUDA runtime hook declarations, OpenCL address spaces, static-local mangling numbers, multiversion flags, module-private flags, and extern C context visibility.

**Risks**
- Ordering is fragile: attributes, storage class normalization, context adjustment, type fixing, lookup filtering, and merge checks often must happen before later cached linkage/type queries.
- Many rules are language- and target-specific; small changes can regress only one mode such as OpenCL C++, CUDA device compilation, MS ABI DLL import/export, AArch64/RISC-V multiversioning, or WebAssembly tables.
- VLA “fixup” mutates both type and source-location information; incorrect preservation can break diagnostics or redeclaration matching.
- Extern C and local extern handling intentionally avoid cached visibility in places; replacing helpers with simpler `isExternC()` calls could change linkage outcomes.
- Function multiversioning has subtle duplicate/redeclaration behavior and target-specific compatibility exceptions.
- Shadow diagnostics defer in lambda cases; eager warnings can produce false positives when capture information is not yet complete.

**Study Notes**
- Read `ActOnVariableDeclarator` and `ActOnFunctionDeclarator` as orchestration functions: they create declarations early, then progressively refine context, attributes, linkage, templates, and diagnostics.
- Track both `CurContext` and `DC`; semantic and lexical contexts often differ for qualified declarations, friends, local externs, and out-of-line members.
- `Previous` is not just lookup output; it is repeatedly filtered, cleared, shadow-marked, or rewritten to steer merge/redeclaration behavior.
- Attribute checks are split between pre-merge processing, post-merge validation, and target/language-specific late checks.
- Invalid declarations are usually preserved in the AST for recovery, but some cases return `nullptr` to prevent cascaded diagnostics.

### Chunk 3: `chunk-4f822450fcd6-00003-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial view of Clang semantic analysis for declarations, covering variable initialization, parameter/function declaration handling, tag/record/enum creation, and early field validation.

**Purpose:** This chunk implements major `Sema` actions that turn parsed declarations into checked AST declarations. It validates initializers, deduces `auto`, applies language/target rules, attaches attributes, manages function-definition scope state, and diagnoses malformed declarations.

**Important symbols and logic:**
- `CheckSelfReference` / `SelfReferenceChecker`: warns on variable initializers that reference the variable being initialized, with special handling for references, static locals, records, member expressions, copy construction, `std::move`, compound assignment, and lambdas in operator calls.
- `Sema::deduceVarTypeFromInitializer` and `DeduceVariableDeclarationType`: implement `auto` / deduced template specialization deduction from initializers, including init-capture errors, C23 `auto` array restrictions, Objective-C debugger `UnknownAny` coercion, decomposition array handling, ARC/OpenCL/HLSL address-space follow-up, and redeclaration merging.
- `checkNonTrivialCUnion*` visitors: diagnose C unions containing non-trivial ARC/ptrauth/default-init/copy/destruct behavior. These traverse arrays, records, nested unions, and skip unavailable fields.
- `AddInitializerToDecl`: central variable initializer pipeline. It rejects illegal initializers, deduces types, checks complete/non-abstract types, handles language-specific restrictions for modules, OpenCL, HLSL, CUDA-related later checks, `dllimport`, header units, static data members, constant initialization, non-trivial C unions, init style, OpenMP/OpenACC hooks, and final declaration completion.
- `ActOnUninitializedDecl`: handles declarations without explicit initializers, including decomposition errors, constexpr/static data member rules, OpenCL constant requirements, loader-uninitialized rules, tentative definitions, incomplete arrays, references needing init, default initialization, and HLSL pipeline-initialized variables.
- `CheckCompleteVariableDeclaration`: performs post-initializer checks: OpenCL block init requirements, branch-protected scopes, missing global variable declaration warnings, constant initialization / `constinit` / global constructor diagnostics, section pragma application, module initializers, destructor finalization, and structured binding completion.
- `FinalizeDeclaration`, `FinalizeDeclaratorGroup`, `BuildDeclaratorGroup`: final declaration bookkeeping, deferred analysis warnings, pragma section attributes, dll/TLS checks, document comments, declarator-group restrictions for decompositions and non-deduced `auto`, and cross-declarator `auto` deduction consistency.
- Function handling:
  - `ActOnParamDeclarator`, `CheckParameter`, `BuildParmVarDeclForTypedef`: validate parameter storage classes, explicit object parameters, redeclarations, ARC lifetimes, OpenCL address spaces, ObjC by-value object errors, ptrauth, PPC MMA, HLSL resource arrays.
  - `ActOnStartOfFunctionDef`, `ActOnFinishFunctionBody`: enter/exit function semantic context, redefinition checks, function body skipping, lambda reconstruction, return type completeness, parameter scope injection, header-unit restrictions, exception spec resolution, dllimport checks, SYCL kernel entry point transformations, coroutine checks, NRVO, missing prototype diagnostics, constexpr validation, naked function restrictions, invalid jump analysis, availability diagnostics, and deferred device diagnostics.
  - `AddKnownFunctionAttributes`: maps known builtins and replaceable allocation functions to implicit attributes such as `format`, `callback`, `const`, `nonnull`, `nothrow`, `pure`, CUDA host/device, `alloc_size`, `alloc_align`, plus lifetime inference.
- Tag/type handling:
  - `ActOnTag`, `ActOnTagStartDefinition`, `ActOnTagFinishDefinition`, `ActOnDuplicateDefinition`, `ActOnTagDefinitionError`: create/redeclare/use enum/record/class tags, validate enum underlying types, handle friend/reference/dependent lookups, C/C++ redeclaration compatibility, C++ tag mismatch warnings, module/private handling, skipped duplicate definitions, packed/alignment pragmas, injected class names, visibility, API notes, and structural compatibility recovery.
  - `CheckEnumUnderlyingType`, `CheckEnumRedeclaration`, `isAcceptableTagRedeclaration`: enforce enum base type and redeclaration consistency.
- Field handling:
  - `VerifyBitField`, `ActOnField`, `HandleField`, `CheckFieldDecl`: validate member fields, bit-field widths, duplicate members, incomplete/sizeless types, address spaces, OpenCL forbidden field types, variably modified fields, abstract fields, `mutable`, union restrictions, and anonymous bit-field qualifiers.

**Dependencies and integration role:**
- Heavily depends on Clang AST/Sema infrastructure: `Decl`, `VarDecl`, `FunctionDecl`, `TagDecl`, `EnumDecl`, `RecordDecl`, `CXXRecordDecl`, `Expr`, `QualType`, `TypeSourceInfo`, `InitializationSequence`, `LookupResult`, diagnostics, attributes, scopes, modules, and target info.
- Integrates target/language sub-semas: `ObjC()`, `CUDA()`, `OpenCL`, `HLSL()`, `OpenMP()`, `OpenACC()`, `SYCL()`, `AMDGPU()`, `PPC()`.
- Bridges parser callbacks to AST construction and semantic validation. Many functions are direct parser actions: `ActOnInitializerError`, `ActOnUninitializedDecl`, `ActOnParamDeclarator`, `ActOnStartOfFunctionDef`, `ActOnFinishFunctionBody`, `ActOnTag`, and field actions.

**Risks and tricky areas:**
- Many branches are language-version-sensitive: C89/C99/C23, C++11/14/17/20/23/2c, OpenCL, HLSL, CUDA, SYCL, ObjC ARC, MSVC compatibility, GNU mode, modules/header units.
- Declaration validity and recovery are delicate: invalid declarations often still receive recovery expressions or completed definitions to preserve AST invariants.
- Scope and redeclaration handling is high risk: tag injection contexts, friend declarations, using-shadow declarations, local/prototype scopes, module visibility, and skipped duplicate definitions all affect lookup.
- Attribute propagation has ABI/codegen consequences: dllimport/export, section/init_seg, TLS alignment, allocation attributes, builtin attributes, visibility, CUDA host/device, and lifetime attributes.
- Constant initialization checks are cached locally and feed diagnostics, section choice, global constructor warnings, `constinit`, and module initializer emission.
- Function body handling must pop contexts in the right order; comments explicitly note RAII/context-order requirements for immediate functions and lambdas.

**Study notes:**
- Read `AddInitializerToDecl` and `CheckCompleteVariableDeclaration` together: the former performs initialization and attaches the initializer; the latter applies final semantic and ABI-facing checks.
- `ActOnTag` is the central model for how Clang represents tag declarations across C/C++ lookup, redeclaration, definition, friend, template, and module cases.
- `ActOnStartOfFunctionDef` and `ActOnFinishFunctionBody` form a paired state machine around function body parsing; most per-function diagnostics are delayed until the finish path.
- The repeated pattern is: recover enough to preserve AST structure, mark invalid where necessary, and avoid cascading diagnostics where an earlier semantic step already failed.

### Chunk 4: `chunk-4f822450fcd6-00004-of-00004`

## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial chunk covering Clang semantic analysis for record fields, enum constants/bodies, pragmas, top-level statements, and function emission decisions.

**Purpose:**  
This section implements Sema actions that finalize fields in records/Objective-C containers, validate C/C++/ObjC layout rules, compute C++ special member eligibility, process enum constants and enum bodies, handle selected pragmas, and decide whether functions are emitted for CUDA/OpenMP/SYCL/device contexts.

**Important symbols/configuration:**

- `Sema::CheckNontrivialField`: rejects or warns on non-trivial union/anonymous-struct members, with special Objective-C++ ARC system-header handling.
- `Sema::ActOnFields`: central record/ivar finalization path. Validates field completeness, flexible array members, ObjC object fields, ARC/GC ownership, volatile/object-member flags, C triviality flags, MS bitfield packing warnings, C++ final overriders, implicit members, selected destructor, eligible special members, randomize-layout, alignment attributes, and zero-size aggregate diagnostics.
- `ComputeSelectedDestructor`: performs overload resolution among prospective destructors and stores the selected destructor on `CXXRecordDecl`.
- `SetEligibleMethods` / `ComputeSpecialMemberFunctionsEligiblity`: evaluates constrained special member functions and marks eligible constructors/assignment operators.
- `Sema::EntirelyFunctionPointers`: detects structs composed entirely of function pointers or nested such structs, used for automatic randstruct layout randomization.
- `Sema::CheckEnumConstant`: validates and types enumerator initializers, handles fixed underlying types, C/C++ differences, C23 enum extensions, overflow, and implicit enumerator increments.
- `Sema::ActOnEnumConstant`: creates enum constants, checks redeclarations/shadowing, applies attributes/API notes, and pushes constants into scope.
- `Sema::ActOnEnumBody`: computes enum underlying/promotion types, retargets enumerator types/values, completes the enum, checks duplicate enum values, suspicious comparison typos, closed-flag enum validity, and alignas underalignment.
- `CheckForDuplicateEnumValues`: warns when implicit enum values duplicate earlier values, with exemptions for explicit aliases and simple `prev +/- 1` patterns.
- `CheckForComparisonInEnumInitializer`: warns on likely typo patterns such as `1 < X` amid bitwise enum initializers, suggesting `<<` or `>>`.
- `Sema::IsValueInFlagEnum`: caches flag bits for closed flag enums and validates bitmask-compatible values.
- `ActOnPragmaRedefineExtname`, `ActOnPragmaWeakID`, `ActOnPragmaWeakAlias`: attach or defer ABI/linkage-relevant attributes from pragmas.
- `Sema::getEmissionStatus`: classifies functions as emitted, discarded, template-discarded, CUDA-discarded, or OpenMP-discarded based on language/device mode and linkage.
- `Sema::isRedefinitionAllowedFor`: module-aware visible-definition check for redefinition handling.

**Dependencies and integration role:**  
This code sits deep in Clang’s semantic pipeline and depends heavily on AST node types (`RecordDecl`, `CXXRecordDecl`, `FieldDecl`, `EnumDecl`, `EnumConstantDecl`, `FunctionDecl`), `ASTContext`, diagnostics, target info, language options, attribute processing, Objective-C/CUDA/OpenMP/SYCL helpers, overload resolution, constraint checking, and ABI/layout state. It bridges parser actions into finalized AST declarations and records semantic facts later used by layout, code generation, diagnostics, module visibility, and device compilation.

**Risks and edge cases:**

- `ActOnFields` is high-risk because it mutates many record properties after field validation; ordering matters for layout, attributes, destructor deletion, randomization, and diagnostics.
- Flexible array handling has many dialect-specific branches: C99/C23, GNU/MS extensions, unions, virtual bases, nested flexible-array-containing records, ObjC ivars, and non-trivial destructors.
- C++ special member eligibility depends on constraints and “more constrained” comparison; template instantiation and constrained overload behavior are subtle.
- Destructor selection has recovery behavior after ambiguity/no viable destructor by selecting the first candidate to keep later compiler phases moving.
- Enum typing is dialect-sensitive: fixed underlying types, C++ enumerator typing, C23 member typing, int representability, overflow promotion, and target integer widths all affect ABI-visible results.
- `getEmissionStatus` is sensitive to CUDA/OpenMP/SYCL compilation mode and external linkage; mistakes can cause missing or extra device/host symbols.
- Randstruct auto-randomization depends on recognizing “entirely function pointer” structs and avoiding explicit `no_randomize_layout`.

**Study notes:**

- Treat `ActOnFields` as the main record-completion checkpoint: most record-level semantic flags are finalized here.
- For ABI behavior, focus on flexible arrays, enum underlying type selection, record argument-passing restrictions, pragma weak/extname attributes, and device function emission.
- For C++20 constraints behavior, study `AreSpecialMemberFunctionsSameKind` and `SetEligibleMethods`.
- For diagnostics behavior, note that many checks intentionally downgrade to warnings/extensions depending on `LangOpts`, target triple, system headers, or compatibility modes.
