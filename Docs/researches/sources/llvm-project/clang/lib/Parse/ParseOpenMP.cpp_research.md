# Research: sources/llvm-project/clang/lib/Parse/ParseOpenMP.cpp

Source group: `group-004955-77f7a9c46fb5`
Grouped report: `Docs/researches/groups/group-004955-77f7a9c46fb5_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseOpenMP.cpp`

Purpose: this is Clang’s parser-side implementation for OpenMP pragmas and clauses. It converts token streams beginning at `#pragma omp ...` into parser-level directive/clause structures, performs early syntactic/version gating, and hands semantically meaningful fragments to `SemaOpenMP` via `Actions.OpenMP()` hooks.

Important symbols/configuration:
- `parseOpenMPDirectiveKind`, `checkOpenMPDirectiveName`: recognize directive spellings with `DirectiveNameParser`, validate against `LangOpts.OpenMP`, and emit forward-version spelling warnings.
- `ParseOpenMPDeclarativeDirectiveWithExtDecl`, `ParseOpenMPDeclarativeOrExecutableDirective`: top-level dispatchers for declarative vs executable/informational directives.
- Directive-specific parsers:
  - `ParseOpenMPDeclareReductionDirective`
  - `ParseOpenMPDeclareMapperDirective`
  - `ParseOpenMPDeclareBeginVariantDirective`
  - `ParseOMPDeclareSimdClauses`
  - `ParseOMPDeclareVariantClauses`
  - `ParseOMPDeclareTargetClauses`
  - `ParseOpenMPAssumesDirective`
- Clause parsing core:
  - `ParseOpenMPClause(DKind, CKind, FirstClause)` centralizes allowed-clause checks, duplicate detection, version diagnostics, and dispatch to clause-specific helpers.
  - Helpers include `ParseOpenMPSingleExprClause`, `ParseOpenMPSingleExprWithArgClause`, `ParseOpenMPVarListClause`, `ParseOpenMPSizesClause`, `ParseOpenMPCountsClause`, `ParseOpenMPUsesAllocatorClause`, `ParseOpenMPInteropClause`, `ParseOpenMPOMPXAttributesClause`.
- Context/trait parsing for `declare variant` and `metadirective`:
  - `parseOMPContextSelectors`, `parseOMPContextSelectorSet`, `parseOMPContextSelector`, `parseOMPContextProperty`
  - duplicate detection via `checkForDuplicates`
  - extension validation via `checkExtensionProperty`
- RAII/state helpers:
  - `DeclDirectiveListParserHelper`, `FNContextRAII`
  - `BalancedDelimiterTracker`, `TentativeParsingAction`, `ParseScope`, `ColonProtectionRAIIObject`
- Major configuration knobs are `LangOpts.OpenMP`, `LangOpts.CPlusPlus`, `LangOpts.OpenMPIRBuilder`, and `LangOpts.OpenMPExtensions`; many branches are version-specific for 5.0/5.1/5.2/6.0/6.1 behavior.

Dependencies:
- Parser infrastructure: `Parser`, `Preprocessor`, token APIs, scope management, delimiter trackers.
- Semantic layer: heavy reliance on `Sema`, especially `SemaOpenMP`, for AST construction and semantic checks (`ActOn...`, `Check...`, `lookup...`).
- OpenMP metadata/utilities from LLVM frontend: directive/clause kind lookup, context trait modeling, `VariantMatchInfo`, `TargetOMPContext`, assumption mappings.
- AST types: `Expr`, `Decl`, `QualType`, `DeclarationName`, `OMPTraitInfo`, `OMPClause`.

Integration role:
- Sits between lexical/preprocessor annotations and semantic analysis.
- Encodes OpenMP grammar variants and version evolution directly in the parser, so later semantic stages receive structured inputs instead of raw token streams.
- Handles both pragma parsing and delayed parsing for class-scope constructs (`declare_reduction`, `declare_mapper`) through cached tokens / `LateParsedPragma`.
- Supplies metadirective/variant trait information used to choose context-sensitive directive behavior before full semantic lowering.

Risks:
- Very large monolithic parser with many directive- and version-specific branches; changes for new OpenMP revisions can easily regress older syntax paths.
- Error recovery is complex and fragile: many `SkipUntil`, reinjected tokens, tentative parses, and nested delimiter trackers can desynchronize token state if modified incorrectly.
- Clause uniqueness/version checks are distributed between generic and special-case code; easy to introduce inconsistent diagnostics.
- `declare variant` / metadirective context parsing merges traits across nested scopes and compares score/condition expressions structurally only in limited ways; behavior is subtle and easy to misread.
- Some parsing depends on token spelling rather than stronger structural forms (`identifier` text checks like `"initializer"`, `"iterator"`, `"fallback"`), so spelling-based paths are maintenance-sensitive.
- OpenMP extension handling (`ompx_*`, AMDGPU/CUDA attributes) is wired into the general parser, increasing coupling to target-specific semantics.

Study notes:
- Read top-down from `ParseOpenMPDeclarativeOrExecutableDirective` and `ParseOpenMPDeclarativeDirectiveWithExtDecl`; they define the overall control flow.
- Then follow `ParseOpenMPClause` and its helper families; most directive behavior reduces to clause parsing plus `SemaOpenMP` callbacks.
- For OpenMP version behavior, search the `getLangOpts().OpenMP` branches; this file encodes migration points such as `declare target` `to` vs `enter`, `uses_allocators` syntax changes, and newer modifiers.
- For `declare variant`/`metadirective`, the key mental model is: parse trait sets/selectors/properties into `OMPTraitInfo`, convert to `VariantMatchInfo`, then evaluate applicability with `TargetOMPContext`.
- Parser/semantic boundary is clean in shape but dense in call count: most functions validate syntax and collect locations/expressions, while final AST meaning is delegated to `Actions.OpenMP().ActOn...`.
