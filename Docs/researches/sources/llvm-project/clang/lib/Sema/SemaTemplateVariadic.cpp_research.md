# Research: sources/llvm-project/clang/lib/Sema/SemaTemplateVariadic.cpp

Source group: `group-004983-7a1098246f18`
Grouped report: `Docs/researches/groups/group-004983-7a1098246f18_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaTemplateVariadic.cpp`

Implements Clang Sema handling for C++ variadic templates and related newer forms: detecting unexpanded parameter packs, validating/creating pack expansions, sizing expansions during instantiation, and building AST nodes for `sizeof...`, fold expressions, and pack indexing.

- Purpose:
  - Central semantic checks for `[temp.variadic]` rules: unexpanded pack use is ill-formed unless in specific deferred contexts.
  - Bridges parser-level constructs (`ParsedTemplateArgument`, `ParsedType`, `Declarator`) into AST forms like `PackExpansionType`, `PackExpansionExpr`, `CXXFoldExpr`, `PackIndexingExpr`, and `SizeOfPackExpr`.
  - Computes whether a pack expansion can be performed now, must be retained for partial substitution, or must be deferred.

- Important symbols and behavior:
  - `CollectUnexpandedParameterPacksVisitor`: specialized `DynamicRecursiveASTVisitor` that finds unexpanded packs while aggressively pruning traversal into already-expanded constructs. Key details:
    - Records packs from `TemplateTypeParmType`, `DeclRefExpr`, `TemplateName`, unresolved lookup, and builtin pack-producing template types.
    - Suppresses traversal into pack expansions, fold expressions, pack-expanded attributes, using-decls, base specifiers, ctor initializers, etc.
    - Has special lambda/block handling via `InLambdaOrBlock` and `DepthLimit` to distinguish locally-declared packs from outer packs.
    - Supports builtin pack-producing templates through `TryTraverseSpecializationProducingPacks`, `SubstBuiltinTemplatePackType`, and `TemplateSpecializationType`.
  - `Sema::DiagnoseUnexpandedParameterPacks` and overloads:
    - Shared diagnostic path for types, expressions, requires-expressions, scope specs, declaration names, templates, and template arguments.
    - Filters lambda/block-local pack references and can mark the enclosing capture scope as `ContainsUnexpandedParameterPack` instead of erroring immediately.
  - `ActOnPackExpansion` / `CheckPackExpansion`:
    - Validate that a pattern actually contains an unexpanded pack (or deduced type in the init-capture desugaring case for types).
    - Build `PackExpansionTypeLoc` / `PackExpansionExpr` and attach ellipsis locations.
  - `CheckParameterPacksForExpansion`:
    - Core expansion-size logic. Determines `ShouldExpand`, `RetainExpansion`, and `NumExpansions`.
    - Handles template parameter packs, function parameter packs, binding packs, substituted builtin template packs, partially substituted packs, and pending nested pack expansions.
    - Emits length-conflict diagnostics when pack sizes disagree.
  - `getNumArgumentsInExpansionFromUnexpanded`, `getNumArgumentsInExpansion`, `getFullyPackExpandedSize`:
    - Helpers for querying expansion sizes when enough substitution state exists.
  - `containsUnexpandedParameterPacks(Declarator&)`:
    - Scans declarator specifiers/chunks, exception specs, trailing return type, member-pointer scope, and trailing requires-clause for pack presence.
  - `ActOnSizeofParameterPackExpr`:
    - Looks up the named pack, uses `ParameterPackValidatorCCC` for typo recovery, and builds `SizeOfPackExpr`.
  - `ActOnPackIndexingExpr` / `BuildPackIndexingExpr`:
    - Require the base expression to name a parameter pack, constant-evaluate the index when possible, bounds-check fully substituted expansions, and diagnose as extension / warning depending on language mode.
  - `ActOnCXXFoldExpr`, `BuildCXXFoldExpr`, `BuildEmptyCXXFoldExpr`:
    - Enforce fold-expression rules, perform first-phase operator lookup, create dependent fold AST, and synthesize empty-fold identities for `&&`, `||`, and `,`.

- Dependencies visible here:
  - AST layer: `Expr`, `ExprObjC`, `TypeLoc`, `DynamicRecursiveASTVisitor`, numerous AST node classes for fold/pack constructs.
  - Sema infrastructure: `Lookup`, `ParsedTemplate`, `ScopeInfo`, `SemaInternal`, `Template`, `LocalInstantiationScope`, diagnostics, current function/lambda scope tracking.
  - LLVM utilities: `SaveAndRestore`, `SmallVector`, `SmallPtrSet`, `ArrayRef`, `APSInt`, `optional`.

- Integration role:
  - This file is the semantic choke point between parser syntax for variadics and instantiated template semantics.
  - It cooperates with current instantiation state (`CurrentInstantiationScope`, `MultiLevelTemplateArgumentList`) to decide whether constructs remain dependent or become concrete.
  - It also preserves source fidelity by building `TypeLoc`/`TemplateArgumentLoc` objects with ellipsis and pattern locations for diagnostics and later phases.

- Risks and subtle points:
  - Lambda/block handling is intentionally conservative; comments note cases that are only “OK for now” and statement-expression duplication remains restricted.
  - Builtin templates that produce packs have partial support; some contexts explicitly reject expansion as unsupported.
  - Several `assert(!Unexpanded.empty())` paths rely on visitor completeness; debug-only intermediate-pack tracking exists because substituted-but-not-yet-expanded forms can otherwise look empty.
  - `CheckParameterPacksForExpansion` mixes many pack sources and deferred states; partial substitution and pending nested pack expansions are easy places for size mismatches or premature diagnostics.
  - `containsUnexpandedParameterPacks(Declarator&)` is manual and enum-driven, so new declarator/specifier forms must be added carefully.

- Study notes:
  - Read this file as three layers: collection (`CollectUnexpandedParameterPacksVisitor`), diagnosis (`Diagnose...` overloads), and construction/sizing (`CheckPackExpansion`, `CheckParameterPacksForExpansion`, fold/indexing builders).
  - The most important control-flow is around deferred expansion: `ShouldExpand`, `RetainExpansion`, `NumExpansions`, and `CurrentInstantiationScope`.
  - New language features already threaded through here include requires-expressions, pack indexing, fold expressions, and builtin pack-producing templates.
