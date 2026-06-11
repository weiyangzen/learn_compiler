# Research: sources/llvm-project/clang/include/clang/AST/OpenMPClause.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/AST/OpenMPClause.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/AST/OpenMPClause.h/chunk-01d7812f828c-00001-of-00002_research.md` |
| 2 | 262144-378992 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/AST/OpenMPClause.h/chunk-01d7812f828c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-01d7812f828c-00001-of-00002`

## `sources/llvm-project/clang/include/clang/AST/OpenMPClause.h`

This header defines Clang AST node classes for many OpenMP clauses. The visible chunk covers the common clause base infrastructure, variable-list and mappable-expression helpers, and a large set of concrete clause classes used by Clang parsing, semantic analysis, AST serialization, traversal, and code generation.

Purpose: provide typed C++ AST representations for OpenMP clause syntax and semantic payloads. Each clause records source locations, clause kind, child expressions/statements for AST traversal, and clause-specific metadata such as modifiers, reduction operators, mapping components, dependency kinds, loop counts, allocators, and memory-order parameters.

Important base symbols and patterns:

- `OMPClause`: root base class storing `StartLoc`, `EndLoc`, and `OpenMPClauseKind`; exposes `children()` and `used_children()` traversal hooks.
- `OMPNoChildClause<ClauseKind>`: reusable base for marker clauses with no child expressions.
- `OMPOneStmtClause<ClauseKind, Base>`: reusable base for clauses with one associated `Stmt *` / `Expr *`, plus `LParenLoc`.
- `OMPClauseWithPreInit`: mixin for clauses needing pre-initialization statements and an OpenMP capture region.
- `OMPClauseWithPostUpdate`: extends pre-init support with a post-update `Expr *`.
- `OMPVarListClause<T>`: CRTP base for clauses that own a trailing list of `Expr *` variables.
- `OMPDirectiveListClause<T>`: CRTP base for clauses that store trailing `OpenMPDirectiveKind` lists.
- `OMPClauseMappableExprCommon` and `OMPMappableExprListClause<T>`: shared machinery for `map`-like clauses, including mappable expression components, base declarations, user-defined mapper references, and component-list iteration.

The file heavily depends on Clang AST types (`Expr`, `Stmt`, `Decl`, `DeclarationNameInfo`, `NestedNameSpecifierLoc`, `ASTContext`, `SourceLocation`) and LLVM support utilities (`ArrayRef`, `MutableArrayRef`, `SmallVector`, `MapVector`, `PointerIntPair`, `TrailingObjects`, iterator utilities, casting helpers). OpenMP enums and constants come from `clang/Basic/OpenMPKinds.h` and `llvm/Frontend/OpenMP/*`.

Concrete clauses visible include simple marker clauses, expression clauses, var-list clauses, reduction/data-sharing clauses, memory-order clauses, assume/error clauses, loop-transformation clauses, and target/offload clauses. Examples include `OMPAllocatorClause`, `OMPAlignClause`, `OMPAllocateClause`, `OMPIfClause`, `OMPFinalClause`, `OMPNumThreadsClause`, `OMPSafelenClause`, `OMPSimdlenClause`, `OMPSizesClause`, `OMPCountsClause`, `OMPPermutationClause`, `OMPFullClause`, `OMPLoopRangeClause`, `OMPPartialClause`, `OMPCollapseClause`, `OMPDefaultClause`, `OMPThreadsetClause`, `OMPTransparentClause`, `OMPProcBindClause`, `OMPAtomicDefaultMemOrderClause`, `OMPAtClause`, `OMPSeverityClause`, `OMPMessageClause`, `OMPScheduleClause`, `OMPOrderedClause`, `OMPNowaitClause`, atomic clauses such as `OMPReadClause`, `OMPWriteClause`, `OMPUpdateClause`, `OMPFailClause`, data-sharing clauses such as `OMPPrivateClause`, `OMPFirstprivateClause`, `OMPLastprivateClause`, `OMPSharedClause`, reduction-family clauses, `OMPLinearClause`, `OMPAlignedClause`, copy clauses, dependency clauses, `OMPMapClause`, `OMPNumTeamsClause`, `OMPThreadLimitClause`, and the start of `OMPGrainsizeClause`.

Integration role: these classes are the AST contract between OpenMP parsing/sema and later compiler stages. `Create` / `CreateEmpty` factory methods indicate allocation through `ASTContext`, with empty variants used for deserialization. `friend class OMPClauseReader` shows AST reader/writer integration. `children()` supports generic AST traversal, while `used_children()` distinguishes expressions that must be evaluated before entering a construct. Codegen-oriented helper arrays are stored beside user-facing clause variables, especially for private copies, reductions, copyin/copyprivate assignment ops, linear updates, dependency loop data, and map components.

Notable storage model: many clauses use `llvm::TrailingObjects` and CRTP to pack variable-sized arrays after the object. Several classes lay out multiple adjacent trailing arrays manually, for example `OMPPrivateClause`, `OMPFirstprivateClause`, `OMPLastprivateClause`, `OMPReductionClause`, `OMPTaskReductionClause`, `OMPInReductionClause`, `OMPLinearClause`, `OMPCopyinClause`, `OMPCopyprivateClause`, `OMPDependClause`, and `OMPMapClause`. Correct `Create` allocation size and accessor ordering are therefore ABI/layout-sensitive within Clang’s AST implementation.

Risks and sharp edges:

- Trailing-object layout must remain exactly consistent between constructors, `Create`, `CreateEmpty`, AST serialization, and accessors.
- Many child iterators use `reinterpret_cast<Stmt **>` over `Expr **`; this relies on `Expr` being a `Stmt` subclass and on contiguous trailing storage.
- `used_children()` intentionally differs from `children()` in some clauses; changing it can affect pre-evaluation, captures, or runtime behavior.
- Some getters assert preconditions, e.g. `OMPUpdateClause` extended-only accessors and mapper accessors requiring `SupportsMapper`.
- Several comments or spellings appear stale or typo-prone, such as “locaiton,” “complilation,” “lasptrivate,” and `setScheduleModifer`; these are cosmetic unless part of public API.
- `OMPPermutationClause` visibly inherits `TrailingObjects<OMPSizesClause, Expr *>` and friends the same specialization, which is unusual in this chunk and worth checking against the implementation before modifying.
- `OMPAllocateClause` has both newer modifier arrays and older-looking `AllocatorModifier` / `AllocatorModifierLoc` fields; visible code sets the arrays in constructors but only exposes `getAllocatorModifier()`, so consistency should be verified in the implementation chunk before edits.

Study notes:

- Start with `OMPClause`, then `OMPVarListClause`, then one representative simple clause, one var-list clause, and `OMPMapClause`.
- For each clause, separate source syntax fields from semantic/codegen helper fields.
- Track which clauses carry `PreInit` or `PostUpdate`; these are important for capture and generated runtime code.
- For reduction and data-sharing clauses, the user variable list is only the first trailing slice; subsequent slices are compiler-generated helper expressions.
- For map-like clauses, understand `MappableComponent` and `component_lists_iterator`; this is the core representation for structured mapping expressions such as members, array sections, and pointer attachment bases.

### Chunk 2: `chunk-01d7812f828c-00002-of-00002`

## `sources/llvm-project/clang/include/clang/AST/OpenMPClause.h`

This chunk defines many Clang AST node classes for OpenMP clauses, mostly as lightweight storage and visitor/printing infrastructure. The classes model source locations, parsed enum modifiers, expression children, mappable variable lists, trailing object layouts, and pre-init helper statements used later by semantic analysis, AST serialization, traversal, pretty-printing, and code generation.

Important symbols include:

- Task loop clauses: `OMPGrainsizeClause`, `OMPNogroupClause`, `OMPNumTasksClause`.
- Simple expression clauses: `OMPHintClause`, `OMPFilterClause`, `OMPXDynCGroupMemClause`, `OMPDetachClause`.
- Scheduling/default clauses: `OMPDistScheduleClause`, `OMPDefaultmapClause`, `OMPOrderClause`, `OMPBindClause`.
- Target data mapping clauses: `OMPToClause`, `OMPFromClause`, `OMPUseDevicePtrClause`, `OMPUseDeviceAddrClause`, `OMPIsDevicePtrClause`, `OMPHasDeviceAddrClause`.
- SIMD/scan clauses: `OMPNontemporalClause`, `OMPInclusiveClause`, `OMPExclusiveClause`.
- Interop clauses: `OMPInitClause`, `OMPUseClause`, `OMPDestroyClause`.
- Dispatch/metadirective-related clauses: `OMPNovariantsClause`, `OMPNocontextClause`.
- Allocator/task-affinity clauses: `OMPUsesAllocatorsClause`, `OMPAffinityClause`.
- OpenMP extension clauses: `OMPDynGroupprivateClause`, `OMPXAttributeClause`, `OMPXBareClause`.
- Shared infrastructure: `OMPClauseVisitorBase`, `OMPClauseVisitor`, `ConstOMPClauseVisitor`, `OMPClausePrinter`, `OMPTraitInfo`, `TargetOMPContext`, `OMPChildren`.

Most clause classes store `SourceLocation` fields for clause delimiters and modifiers, plus enum values such as `OpenMPMotionModifierKind`, `OpenMPDefaultmapClauseKind`, `OpenMPOrderClauseKind`, `OpenMPBindClauseKind`, and extension-specific modifier enums. Expression-bearing clauses expose `children()` for AST traversal, while several return empty `used_children()` because their expressions are stored for syntax/semantic representation but are not treated as used children in that traversal path.

The mappable target clauses are ABI/layout-sensitive. `OMPToClause`, `OMPFromClause`, `OMPUseDevicePtrClause`, `OMPUseDeviceAddrClause`, `OMPIsDevicePtrClause`, and `OMPHasDeviceAddrClause` inherit from `OMPMappableExprListClause` and `llvm::TrailingObjects`. Their `numTrailingObjects` implementations encode exact storage layouts for variable expressions, user-defined mapper refs, declarations, component-list indexes, and mappable components. `OMPToClause` and `OMPFromClause` reserve `2 * varlist_size() + 1` `Expr *` slots, with the final slot used for an iterator modifier. `OMPUseDevicePtrClause` reserves `3 * varlist_size()` expression slots for original vars, private copies, and initializers.

`OMPUsesAllocatorsClause` has its own trailing-object layout: for each allocator it stores allocator expression and allocator-traits expression, plus paired paren locations. Its `Data` struct is the public view of that packed representation. `OMPAffinityClause` similarly stores locator expressions in the varlist and places an optional modifier immediately after `varlist_end()`.

`OMPChildren` is directive-level storage rather than a clause. It owns trailing arrays of `OMPClause *` and `Stmt *`, tracks whether a directive has an associated statement, and provides helpers to recover captured statements for combined OpenMP directives. Its `getCapturedStmt`, `getInnermostCapturedStmt`, and `getRawStmt` routines assume associated statements are `CapturedStmt` chains matching the provided capture-region ordering.

Dependencies visible in this chunk include Clang AST types (`ASTContext`, `Expr`, `Stmt`, `CapturedStmt`, `ValueDecl`, `FunctionDecl`, `Attr`, `NestedNameSpecifierLoc`, `DeclarationNameInfo`, `PrintingPolicy`, `SourceLocation`) and LLVM/OpenMP infrastructure (`llvm::omp::*` enums, `OMP.inc`, `TrailingObjects`, `ArrayRef`, `SmallVector`, `StringRef`, `raw_ostream`, `OMPContext`, `VariantMatchInfo`). `OMPClauseReader` friendship indicates AST deserialization mutates private fields directly.

Integration role: these classes are the typed AST representation for OpenMP clauses. Parsers/Sema likely call `Create` factories, AST readers use `CreateEmpty` plus private setters, visitors dispatch by `getClauseKind()`, printers use generated `Visit<Class>` methods from `OMP.inc`, and codegen/traversal use `children()`, `used_children()`, clause-specific getters, and `OMPChildren` captured-statement accessors.

Risks and sharp edges:

- Several classes use `reinterpret_cast<Stmt **>` over `Expr **` trailing storage. The layout must stay consistent with allocation size and object ordering.
- `getTrailingObjects<Expr *>()[2 * varlist_size()]` iterator modifier access in `OMPToClause`/`OMPFromClause` depends on the extra `+1` slot in `numTrailingObjects`.
- Many getters assume non-null expressions via `cast<Expr>` rather than `cast_or_null`, especially interop `use`; empty or partially deserialized nodes must be populated before use.
- `OMPChildren::getCapturedStmt` assumes a precise nested `CapturedStmt` chain and will assert or hit `llvm_unreachable` if capture-region metadata is inconsistent.
- Some clauses store semantic helper expressions through `OMPClauseWithPreInit`; consumers must check `used_children()` rather than assuming `children()` includes all evaluation-relevant statements.

Study notes: read this file alongside the matching `.cpp` factory implementations and `OMP.inc` enum generation to understand allocation sizes and visitor coverage. For target mapping behavior, focus on `OMPMappableExprListClause`, component-list storage, and the distinction between original vars, mapper refs, private copies, and initializer expressions.
