# Research: sources/llvm-project/clang/lib/Sema/TreeTransform.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Sema/TreeTransform.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/TreeTransform.h/chunk-c70d47d83c3d-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/TreeTransform.h/chunk-c70d47d83c3d-00002-of-00003_research.md` |
| 3 | 524288-713795 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Sema/TreeTransform.h/chunk-c70d47d83c3d-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c70d47d83c3d-00001-of-00003`

## `sources/llvm-project/clang/lib/Sema/TreeTransform.h`

This chunk defines the front half of Clang Sema’s CRTP-based semantic AST transformer, `template <typename Derived> class TreeTransform`. Its purpose is to recursively transform Clang AST nodes, then rebuild them through semantic analysis, while allowing derived transformers such as template instantiation or cloning to override individual transform/rebuild hooks.

Important symbols and mechanisms:
- `TreeTransform<Derived>` owns `Sema &SemaRef` and a `DenseMap<Decl *, Decl *> TransformedLocalDecls` for local declaration remapping.
- `UnexpandedInfo` records pack-expansion state: ellipsis location, original/current expansion counts, whether to expand, retain, or expand under forgotten substitutions.
- RAII helpers:
  - `ForgetPartiallySubstitutedPackRAII` temporarily disables pack substitution and restores partially substituted pack state.
  - `ForgetSubstitutionRAII` temporarily clears template substitution state for late pack expansion.
  - `TemporaryBase` temporarily changes diagnostic base location/entity.
- Core transform entry points include `TransformType`, `TransformStmt`, `TransformExpr`, `TransformInitializer`, `TransformExprs`, `TransformDecl`, `TransformTemplateName`, `TransformTemplateArgument`, and `TransformNestedNameSpecifierLoc`.
- CRTP dispatch is generated heavily through Clang table files:
  - `clang/AST/TypeLocNodes.def`
  - `clang/AST/StmtNodes.inc`
  - `clang/Basic/AttrList.inc`
  - `llvm/Frontend/OpenMP/OMP.inc`

Dependencies and integration:
- This header is tightly coupled to Clang AST, Sema, OpenMP, OpenACC, Objective-C, C++, SYCL, coroutine, template, and diagnostic subsystems.
- Most `Rebuild*` functions delegate directly to `Sema`, `SemaObjC`, `SemaOpenMP`, `SemaOpenACC`, or `SemaSYCL`, preserving semantic checking during transformed AST construction.
- OpenMP and OpenACC integration is explicit: many `RebuildOMP*Clause`, directive, iterator, array-section, and OpenACC construct helpers call `ActOn*` semantic builders.
- C++ integration covers casts, constructors, lambdas, coroutines, exceptions, range-for, concepts/requires-expressions, fold expressions, pack indexing, `typeid`, `uuidof`, traits, `new`/`delete`, and template argument substitution.
- Objective-C integration covers object/object-pointer types, messages, properties, ivars, boxed/array/dictionary literals, `@try`, `@catch`, `@finally`, `@throw`, synchronization, autorelease pools, and fast enumeration.

Notable behavior:
- `AlwaysRebuild()` defaults to true during variadic pack substitution to avoid AST node reuse invariants.
- `AlreadyTransformed(QualType)` defaults to only treating null types as already transformed; derived classes are expected to optimize this.
- `DropCallArgument()` drops default arguments before transforming call arguments.
- `TransformStmt` dispatches statements and routes expressions through `TransformExpr`, wrapping expression statements with `ActOnExprStmt`.
- `TransformInitializer` strips semantic wrapper nodes such as `FullExpr`, `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, `ImplicitCastExpr`, and some initializer-list constructs before rebuilding syntactic initializer forms.
- `TransformExprs` handles expression pack expansions, including elementwise expansion, retained expansions, and default-argument dropping.
- `PreparePackForExpansion` handles template-argument pack expansions and includes special late-expansion handling for builtin template packs whose size becomes known only after substitution.
- `RebuildQualifiedType` performs address-space, pointer-auth, function/reference qualifier, and Objective-C ARC lifetime handling before calling `BuildQualifiedType`.

Risks and sharp edges:
- This file is template-heavy and macro-generated; changes can instantiate across many derived transformers and produce large compile-time or diagnostic fallout.
- Pack expansion control is subtle. Incorrect `NumExpansions`, retained expansion, or substitution-forgetting behavior can violate AST invariants or silently produce wrong template instantiations.
- Many rebuild functions intentionally re-run semantic analysis. Replacing them with direct AST construction can skip diagnostics or semantic normalization.
- `TransformInitializer` deliberately strips semantic nodes; changes here can affect initialization semantics, default arguments, lifetime extension, and list initialization.
- `RebuildMemberExpr` has special handling for unnamed fields, temporary materialization, and unevaluated `this` member access; this is a high-risk area for C++ template and dependent-context behavior.
- OpenMP/OpenACC clause rebuilds are broad and repetitive; signature drift with Sema APIs or generated clause definitions is a likely maintenance hazard.
- The visible chunk ends mid-`TransformMemberPointerType`, so member-pointer transformation details are incomplete here.

Study notes:
- Read this as a two-phase framework: `Transform*` recursively rewrites children, while `Rebuild*` semantically constructs the replacement node.
- Derived classes customize behavior by shadowing CRTP methods with matching signatures, not by virtual dispatch.
- Pack expansion handling is central to template instantiation and appears in both expression lists and template argument lists.
- Type transformation preserves source locations through `TypeLocBuilder`; many paths return the original type when unchanged unless `AlwaysRebuild()` is active.
- For ABI/binary-tooling relevance, this code affects the semantic AST that later feeds mangling, code generation, OpenMP/OpenACC lowering, C++ lambda/coroutine handling, and template instantiation correctness.

### Chunk 2: `chunk-c70d47d83c3d-00002-of-00003`

## `sources/llvm-project/clang/lib/Sema/TreeTransform.h`

This chunk defines many `TreeTransform<Derived>` template methods used by Clang Sema to transform AST type, statement, attribute, OpenMP, and OpenACC nodes, typically during template instantiation or dependent-code rewriting. The implementation follows CRTP: default traversal logic lives here, while semantic rebuilding and customization are delegated through `getDerived().Transform*`, `Rebuild*`, `AlwaysRebuild()`, and pack-expansion hooks.

Important symbols and flows:

- Type transformations cover arrays, vectors, matrices, address spaces, function proto/no-proto types, typedef/using/tag/dependent-name types, `auto`, template specializations, attributed types, Objective-C types, `_Atomic`, pipe, `_BitInt`, pack expansions, and pack indexing.
- Expression evaluation contexts are carefully set with `EnterExpressionEvaluationContext`, especially for constant-evaluated array bounds, vector sizes, matrix dimensions, `noexcept`, `decltype`, `typeof`, address spaces, and `_BitInt` widths.
- Function type transformation preserves source order rules: trailing return types instantiate parameters first so return types can reference parameters.
- Parameter pack handling is central: `TransformFunctionTypeParam`, `TransformFunctionTypeParams`, `TryExpandParameterPacks`, `ArgPackSubstIndexRAII`, and `ForgetPartiallySubstitutedPackRAII` manage expansion, retained expansions, and partially substituted packs.
- Exception specs are transformed through `TransformExceptionSpec`, including computed `noexcept`, dynamic exception types, and pack-expanded exception specifications.
- Statement transformations cover compound/control-flow statements, labels/goto, returns, declarations, GNU/MS asm, coroutines, Objective-C statements, C++ try/catch/range-for, SEH, and Microsoft extensions.
- OpenMP transformations rebuild executable/informational directives, enter/exit DSA blocks, transform clauses, and re-run semantic hooks through `SemaOpenMP`.
- OpenACC transformations use a local `OpenACCClauseTransform` visitor to transform clause-specific expressions/varlists and rebuild constructs through `SemaOpenACC`.

Key dependencies visible in this chunk:

- Clang AST/Sema types: `QualType`, `TypeLocBuilder`, `TypeSourceInfo`, `ExprResult`, `StmtResult`, `ParmVarDecl`, `FunctionProtoType::ExtProtoInfo`, `CXXScopeSpec`, `NestedNameSpecifierLoc`.
- Semantic services from `SemaRef` / `getSema()`: `ActOnConstantExpression`, `ActOnFinishFullExpr`, `ActOnNoexceptSpec`, `TransformCondition`, OpenMP/OpenACC semantic validation, coroutine builders, exception checking, and diagnostics.
- LLVM utilities: `SmallVector`, `ArrayRef`, `std::optional`, `llvm::zip`, `llvm::erase_if`, `llvm_unreachable`.
- Generated include tables: `clang/Basic/AttrList.inc` and `clang/Basic/OpenACCClauses.def`.

Integration role:

- This is the semantic AST rewriting backbone for Clang. It preserves source locations via `TypeLoc`/`Stmt` rebuilds while allowing derived transforms to substitute template arguments, map declarations, and re-run semantic validation.
- Rebuild functions are not just structural constructors; many call back into Sema to enforce language rules after transformation.
- OpenMP/OpenACC handling is integrated with directive-specific semantic state machines, so transforming a directive also re-enters directive regions, clause contexts, and associated-statement checks.

Risks and sharp edges:

- Many paths return null/error immediately; derived transforms must preserve these contracts or later AST construction can see invalid nodes.
- Pack expansion logic is subtle: wrong `indexAdjustment`, `NumExpansions`, or `RetainExpansion` handling can corrupt parameter indices or lose packs.
- Some transforms intentionally always rebuild, such as case/goto/return/coroutine statements, because semantic attachment or context may change.
- Several branches rely on matching `TypeLoc` layout across related types, for example array and matrix transforms; future AST layout changes could invalidate these assumptions.
- Some comments mark known gaps: ext-vector loc nesting, source locations for exception-spec pack ellipses, dependent attributed operands, and OpenMP metadirective instantiation unsupported.
- `llvm_unreachable` is used for constructs expected not to appear in dependent contexts; if parser/Sema invariants change, these become hard crashes.

Study notes:

- Read this as a template-instantiation visitor plus semantic rebuilder, not a generic AST clone.
- Track three recurring patterns: transform children, compare with old nodes or `AlwaysRebuild()`, then call `Rebuild*` and push new source-location info.
- For language extensions, note how transformation is paired with validation: OpenMP/OpenACC clauses, coroutine bodies, range-for lifetime extension, and asm operands all re-enter Sema-specific checks.
- The chunk starts mid-member-pointer transformation and ends mid-`TransformOpenACCUpdateConstruct`, so some surrounding declarations, helper defaults, and final OpenACC construct handling are not visible here.

### Chunk 3: `chunk-c70d47d83c3d-00003-of-00003`

## `sources/llvm-project/clang/lib/Sema/TreeTransform.h`

**Purpose:** This chunk implements many `TreeTransform<Derived>` template methods for transforming and rebuilding Clang AST statements, expressions, and types during semantic transformations such as template instantiation, dependent expression substitution, lambda rebuilding, OpenACC/OpenMP handling, and C++/ObjC language feature reconstruction.

**Important symbols/configuration:** Key entry points include `Transform*` methods for OpenACC constructs, common expressions (`DeclRefExpr`, `CallExpr`, `MemberExpr`, casts, literals), C++ constructs (`LambdaExpr`, `CXXNewExpr`, `CXXFoldExpr`, requires-expressions, pack indexing), Objective-C expressions, blocks, captured statements, and HLSL/SYCL-specific nodes. Rebuild hooks such as `RebuildPointerType`, `RebuildArrayType`, `RebuildCXXOperatorCallExpr`, and `RebuildTemplateSpecializationType` delegate semantic reconstruction back through `SemaRef` or `getDerived()`.

**Dependencies:** The code is tightly coupled to Clang Sema and AST APIs: `SemaRef`, `SemaOpenACC`, `SemaOpenMP`, `Sema::FPFeaturesStateRAII`, `EnterExpressionEvaluationContext`, `LookupResult`, `TemplateArgumentListInfo`, `TypeLocBuilder`, `LambdaScopeInfo`, `CXXScopeSpec`, and many AST node classes. It also uses LLVM containers and utilities such as `SmallVector`, `ArrayRef`, `PointerUnion`, `APInt`, and `std::optional`.

**Integration role:** `TreeTransform` acts as a CRTP framework: default behavior lives here, while `Derived` supplies policy-specific transforms, rebuilds, declaration mapping, pack expansion decisions, and local-declaration tracking. The visible code repeatedly transforms children, checks `AlwaysRebuild()`, preserves existing AST nodes when safe, and otherwise calls semantic rebuild paths so implicit conversions, overload resolution, references, captures, constraints, and diagnostics are recomputed.

**Risks:** Several paths rely on fake or FIXME source locations, especially rebuilt calls, member expressions, casts, new expressions, and vector/matrix accessors. `TransformCXXReflectExpr` is explicitly unimplemented and asserts. Some methods use `llvm_unreachable` for AST forms expected not to appear in syntactic positions. Pack expansion, lambda capture rebuilding, fold-expression expansion, and requires-expression transformation are high-risk areas because they manage substitution indices, retained expansions, declaration contexts, and dependent state manually.

**Study notes:** A useful reading strategy is to separate three patterns: trivial node preservation, child-transform plus semantic rebuild, and special-context transforms. Pay close attention to evaluation-context RAII around unevaluated operands, constant evaluation, initializer lists, statement expressions, requires-expressions, and lambdas. Also note the recurring instantiation-specific side effects: when reusing an old node, the code often still marks declarations, members, constructors, destructors, functions, or `this` as referenced in the new context.
