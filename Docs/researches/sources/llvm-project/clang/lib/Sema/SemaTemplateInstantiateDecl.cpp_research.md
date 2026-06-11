# Research: sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiateDecl.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiateDecl.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiateDecl.cpp/chunk-8a6d39bb5327-00001-of-00002_research.md` |
| 2 | 262144-294630 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiateDecl.cpp/chunk-8a6d39bb5327-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8a6d39bb5327-00001-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiateDecl.cpp`

This chunk is the front portion of Clang Sema’s declaration template instantiation implementation. It converts template-pattern `Decl` AST nodes into instantiated declarations, while preserving redeclaration links, lexical/semantic contexts, attributes, mangling metadata, default arguments, exception specs, OpenMP/OpenACC metadata, and target-specific semantics.

Important visible entry points include `Sema::SubstDecl`, `Sema::InstantiateAttrs`, `Sema::InstantiateAttrsForDecl`, `Sema::SubstTemplateParams`, `Sema::InstantiateFunctionDeclaration`, `Sema::InstantiateFunctionDefinition`, `Sema::BuildVariableInstantiation`, `Sema::InstantiateVariableInitializer`, and the beginning of `Sema::InstantiateVariableDefinition`. Most per-declaration behavior lives in `TemplateDeclInstantiator::Visit*` methods for typedefs, aliases, records, enums, variables, fields, friends, function templates, class/var template specializations, template parameters, using declarations, OpenMP declarations, and OpenACC declarations.

Key helpers manage hard cases: `SubstQualifier` substitutes nested-name specifiers under the correct declaration context; `getPreviousDeclForInstantiation` avoids linking redeclarations across different class definitions; `adjustFunctionTypeForInstantiation` preserves function ext-info not represented in source info; `adjustForRewrite` rewrites defaulted spaceship declarations into `operator==`; `InitFunctionInstantiation` and `InitMethodInstantiation` copy common function state, instantiate/defer exception specs, instantiate attributes, and preserve mangling numbers.

Attribute instantiation is a major responsibility. The file has custom handling for dependent or semantically special attributes including `AlignedAttr`, `AssumeAlignedAttr`, `AlignValueAttr`, `AllocAlignAttr`, `AnnotateAttr`, constructor/destructor priority attrs, `enable_if`, `diagnose_if`, CUDA launch bounds / cluster dims / grid constant, AMDGPU workgroup/waves attrs, HLSL parameter/matrix attrs, OpenMP declare simd/variant attrs, OpenACC routine attrs, Swift `ParameterABIAttr`, ObjC consumed attrs, SYCL kernel attrs, `MallocSpanAttr`, `CleanupAttr`, DLL import/export precedence, and thread-safety checks. Generic attribute cloning is delegated to generated code from `clang/Sema/AttrTemplateInstantiate.inc`.

Dependencies are broad across Clang Sema and AST: `TreeTransform`, declaration/type/expr AST classes, `LocalInstantiationScope`, `MultiLevelTemplateArgumentList`, `EnterExpressionEvaluationContext`, target hooks for CUDA/AMDGPU/HLSL/OpenMP/OpenACC/ObjC/Swift, diagnostics, `ASTConsumer`, `ASTMutationListener`, and LLVM time tracing. Integration with codegen-facing infrastructure appears through `Consumer.HandleTopLevelDecl`, `Consumer.HandleCXXStaticMemberVarInstantiation`, mangling/static-local number forwarding, builtin filtering, DLL checks, and target ABI checks.

OpenACC support is implemented through `OpenACCDeclClauseInstantiator`, which substitutes declaration-clause expressions and validates rebuilt clauses through `SemaOpenACC`. OpenMP support instantiates threadprivate/groupprivate/allocate/reduction/mapper declarations and declare simd/variant attributes, carefully rebuilding clause expressions and local variable mappings.

Risks and invariants are concentrated around context and scope correctness. Friend declarations, local extern declarations, local classes, lambdas, pack expansions, abbreviated template constraints, defaulted special members, delayed exception specs, and late-parsed attributes all require precise `DeclContext`, `LexicalDeclContext`, and `LocalInstantiationScope` handling. Several paths return `nullptr` or mark declarations invalid after diagnostics; callers must tolerate partially built declarations. ABI-sensitive state such as mangling numbers, static local numbers, calling-convention/ext-info, parameter ABI attributes, DLL attributes, and target-specific kernel/workgroup attributes must remain synchronized with instantiated types.

Study notes: read this file as the bridge between template substitution and semantic declaration checking. The common pattern is: substitute type/name/qualifier, create the new `Decl`, wire redeclaration or template-specialization relationships, instantiate attributes/defaults/initializers, run semantic checks, then add the declaration to the proper context. Pay special attention to places where instantiation is intentionally delayed: late-parsed attributes, exception specs, function bodies, variable template initializers, and inline/static data member definitions. The chunk ends mid-function inside `InstantiateVariableDefinition`, so later variable-definition completion behavior is not visible here.

### Chunk 2: `chunk-8a6d39bb5327-00002-of-00002`

## `sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiateDecl.cpp` Chunk Notes

**Purpose:**  
This chunk covers Clang semantic instantiation logic for template declarations, especially constructor member initializers, mapping template-pattern declarations to instantiated declarations, and draining pending implicit instantiations for functions and variables.

**Important Symbols / Logic:**

- `Sema::InstantiateMemInitializers`
  - Instantiates written constructor mem-initializers from a template constructor into a new constructor.
  - Handles base/member/indirect-member/delegating initializers.
  - Special-cases pack-expansion initializers using:
    - `collectUnexpandedParameterPacks`
    - `CheckParameterPacksForExpansion`
    - `ArgPackSubstIndexRAII`
  - Rebuilds instantiated initializers through:
    - `SubstInitializer`
    - `SubstType`
    - `BuildBaseInitializer`
    - `BuildDelegatingInitializer`
    - `BuildMemberInitializer`
    - `ActOnMemInitializers`
  - Marks declarations invalid on failed substitution or rebuild.

- `isInstantiationOf(...)` overloads
  - A family of helpers that determine whether one declaration is an instantiation of another.
  - Covers:
    - `ClassTemplateDecl`
    - `FunctionTemplateDecl`
    - `ClassTemplatePartialSpecializationDecl`
    - `CXXRecordDecl`
    - `FunctionDecl`
    - `EnumDecl`
    - `UsingDecl`
    - `UsingShadowDecl`
    - unresolved using declarations
    - static data members
  - Most variants walk canonical declarations and `getInstantiatedFrom...` chains.

- `findInstantiationOf`
  - Searches a declaration range for the instantiated form of a pattern declaration using `isInstantiationOf`.

- `Sema::FindInstantiatedContext`
  - Maps a dependent declaration context to its instantiated context through `FindInstantiatedDecl`.

- `isDependentContextAtLevel`
  - Determines whether a context is dependent relative to the retained outer template levels.
  - Important for partial substitution, where outer templates may intentionally remain dependent.

- `Sema::FindInstantiatedDecl`
  - Core lookup/mapping routine for finding the instantiated declaration corresponding to a template-pattern declaration.
  - Handles local declarations through `CurrentInstantiationScope`.
  - Supports parameter packs via `ArgPackSubstIndex`.
  - Leaves template parameters mapped to themselves during partial substitution when no concrete arguments exist yet.
  - Lazily instantiates some local declarations used before definition, including local classes, enums, labels, and certain typedefs in deduction-guide contexts.
  - Handles dependent records, class-template specializations, member class instantiations, implicit deduction guides, and contexts involving partial or explicit specializations.
  - Performs lookup in instantiated parent contexts and diagnoses missing members when appropriate.

- `Sema::PerformPendingInstantiations`
  - Processes pending implicit instantiations.
  - Prioritizes local pending instantiations before global ones.
  - Instantiates function definitions via `InstantiateFunctionDefinition`.
  - Handles multiversioned functions using `forEachMultiversionedFunctionVersion`.
  - Instantiates static data members and variable template specializations through `InstantiateVariableDefinition`.
  - Defers some pending work for PCH/template-at-end-of-TU cases.

- `Sema::PerformDependentDiagnostics`
  - Replays dependent diagnostics from a pattern declaration context.
  - This visible chunk only handles dependent access diagnostics via `HandleDependentAccessCheck`.

**Dependencies / Integration Points:**

- Heavily integrated with Clang AST declaration types: `NamedDecl`, `DeclContext`, `CXXRecordDecl`, `FunctionDecl`, `VarDecl`, `EnumDecl`, `UsingDecl`, `UsingShadowDecl`, `FieldDecl`, `LabelDecl`, template declarations, and specialization declarations.
- Depends on Sema substitution and rebuild machinery:
  - `SubstDecl`
  - `SubstType`
  - `SubstInitializer`
  - `SubstDeclarationNameInfo`
  - `CheckTemplateIdType`
- Uses template argument state through `MultiLevelTemplateArgumentList`.
- Uses local-instantiation tracking via `CurrentInstantiationScope`.
- Interacts with diagnostics, invalid-declaration propagation, and Clang’s template specialization kind model.
- ABI/binary relevance is indirect: this code determines which function and variable template definitions are instantiated, which affects emitted declarations/definitions downstream.

**Risks / Fragile Areas:**

- Declaration matching is subtle. `isInstantiationOf` falls back to name equality in some cases, but uses richer canonical and instantiated-from chains for known declaration kinds.
- Anonymous and unnamed declarations require full declaration-context scans, which are explicitly marked as a FIXME.
- `FindInstantiatedDecl` has many special cases for local declarations, lambdas, deduction guides, parameter packs, invalid declarations, and partial substitution. Small changes can affect template correctness broadly.
- Some paths rely on assertions, for example label handling and pack-substitution assumptions.
- Missing instantiated declarations can lead to diagnostics, silent recovery for invalid code, or `llvm_unreachable`, depending on context.
- Deduction-guide handling constructs a template-id type from innermost template arguments; invalid or dependent results are handled carefully to avoid assertion failures.

**Study Notes:**

- This chunk is about mapping “template pattern world” declarations to “instantiated world” declarations.
- `FindInstantiatedDecl` is the central function to study first; the many `isInstantiationOf` helpers exist to support its lookup step.
- Constructor initializer instantiation is separate but follows the same pattern: substitute expressions/types, map referenced members, rebuild semantic AST nodes.
- Pending instantiation processing shows how Clang defers template body work and later materializes function or variable definitions when needed.
- The code is defensive around invalid declarations and incomplete instantiation state, reflecting that template instantiation often runs during recovery from earlier semantic errors.
