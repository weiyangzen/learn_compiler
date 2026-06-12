# Research: sources/llvm-project/flang/lib/Semantics/resolve-directives.cpp

## Purpose

This file performs directive-specific name and symbol resolution for Flang semantic analysis, covering both OpenACC and OpenMP constructs. It walks parser program-unit subtrees, creates or marks directive-local symbols, assigns directive data-sharing/data-mapping flags, resolves common-block and clause references, checks selected directive restrictions, and adjusts `parser::Name::symbol` links when directive scopes introduce host-associated replacement symbols.

## Important APIs/data structures

- `ResolveAccParts(SemanticsContext &, const parser::ProgramUnit &, Scope *)` is the OpenACC entry point; it only runs when `LanguageFeature::OpenACC` is enabled.
- `ResolveOmpParts(SemanticsContext &, const parser::ProgramUnit &)` is the OpenMP entry point; it runs an OpenMP visitor twice when no fatal error appears after the first pass.
- `DirectiveAttributeVisitor<T>` is the shared template base for OpenACC/OpenMP directive visitors. It owns `DirContext` stack state, current directive source/scope, default DSA, defaultmap behavior, explicitly listed symbols, associated loop depth, and helper routines for loop-bound extraction and access-entity creation.
- `DirContext` stores `directiveSource`, directive enum, `Scope &scope`, `defaultDSA`, `objectWithDSA`, OpenMP `defaultMap`, `withinConstruct`, and `associatedLoopLevel`.
- `AccAttributeVisitor` handles OpenACC block, combined, loop, standalone, declarative, routine, wait, atomic, and cache constructs. It maps clauses to `Symbol::Flag::Acc*` flags and tracks duplicate data-sharing objects and duplicate `use_device` objects.
- `OmpAttributeVisitor` handles OpenMP block, standalone, loop, sections, section, critical, declare target/mapper/reduction, threadprivate, allocate, assume, atomic, dispatch, allocators, utility, declare variant, and many clause forms. It maps clauses to `Symbol::Flag::Omp*` flags and implements predetermined, explicit, and implicit DSA behavior.
- Flag groups such as `dataSharingAttributeFlags`, `dataMappingAttributeFlags`, `privateDataSharingAttributeFlags`, `ompFlagsRequireNewSymbol`, and `ompFlagsRequireMark` are the main policy tables for choosing whether a directive reference creates a replacement symbol or marks an existing one.
- OpenACC helpers include `ResolveAccObjectList`, `ResolveAccObject`, `ResolveAccCommonBlockName`, `CheckAssociatedLoop`, `AllowOnlyArrayAndSubArray`, `DoNotAllowAssumedSizedArray`, `EnsureAllocatableOrPointer`, and `AddRoutineInfoToSymbol`.
- OpenMP helpers include `ResolveOmpObjectList`, `ResolveOmpDesignator`, `ResolveOmpCommonBlock`, `ResolveOmpName`, `CreateImplicitSymbols`, `PrivatizeAssociatedLoopIndex`, `ResolveSeqLoopIndexInParallelOrTaskConstruct`, `CheckMultipleAppearances`, `CheckDataCopyingClause`, `CheckObjectIsPrivatizable`, and `AddOmpRequiresToScope`.

## Control flow

`ResolveAccParts` constructs `AccAttributeVisitor` and walks the supplied `parser::ProgramUnit`. The visitor pushes a `DirContext` on directive entry, resolves clauses during `Pre`/`Post` callbacks, sets `withinConstruct` once the directive body begins, and pops context on construct exit. OpenACC loop and combined constructs compute collapse depth from clauses, validate that enough associated loops exist, privatize loop indices, and reject invalid loop-nest shapes. Object-list clauses resolve designators or common blocks, mark OpenACC flags, record DSA appearances, and diagnose duplicates.

`ResolveOmpParts` constructs `OmpAttributeVisitor` and walks the program unit. If the first pass produces no fatal error, it repeats the walk so sequential loop iteration variables discovered during `DoConstruct` visits can update earlier data references. The OpenMP visitor pushes context for each directive, handles clause-specific object resolution, and uses `Post(parser::Name)` to repair names inside directive scopes and create implicit host-associated symbols according to default, target, parallel, teams, task, and defaultmap rules.

For both directive families, `DeclareAccessEntity` creates a host-associated symbol in a directive scope when a flag requires a new symbol and the referenced object is owned by an outer scope. Mark-only flags are applied directly to existing symbols. Common-block resolution expands named common blocks into their member symbols. OpenMP additionally propagates threadprivate flags through equivalence sets and stores `requires` information on the program-unit symbol.

## Dependencies

- Local semantic headers: `check-acc-structure.h`, `check-omp-structure.h`, and `resolve-names-utils.h`.
- Parser infrastructure: parse-tree nodes, `parser::Walk`, parser OpenMP helpers, parser source utilities, `parser::Name`, `parser::Designator`, directive clause nodes, and `parser::CharBlock`.
- Semantic infrastructure: `SemanticsContext`, `Scope`, `Symbol`, `Attrs`, `HostAssocDetails`, `ObjectEntityDetails`, `ProcEntityDetails`, `SubprogramDetails`, OpenMP DSA/modifier utilities, expression analysis, semantic tools, and equivalence-set lookup.
- Evaluation infrastructure: folding, expression analysis, integer conversion, symbol collection, and type/category helpers.
- LLVM directive enums and helpers: `llvm::acc::Directive`, `llvm::omp::Directive`, directive/clause name conversion, directive set predicates, `StringMap`, `StringRef`, debug streams, and `OMP.h.inc`.

## Integration points

- Called by the broader semantics pipeline after ordinary name resolution has populated many `parser::Name::symbol` links and scopes.
- Mutates the semantic symbol table by creating directive-local host-associated symbols, setting OpenACC/OpenMP `Symbol::Flag` values, updating common-block object references, and storing OpenACC routine metadata in subprogram/procedure details.
- Depends on `context.FindScope(source)` to map directive source locations to the scope that owns directive-local symbols.
- Feeds later semantic checks and lowering through symbol flags such as `OmpPrivate`, `OmpMapTo`, `OmpThreadprivate`, `AccPresent`, `AccRoutine`, and related explicit/implicit/predetermined markers.
- Uses `SemanticsContext::Say`, `Warn`, `MarkAccObjectDuplicate`, language feature gates, OpenMP version options, and fatal-error state to control diagnostics and second-pass OpenMP behavior.

## Risks

- The visitor relies on balanced parser traversal: every pushed directive context must be popped on all paths. New parse-tree node shapes or early returns can leave stale context and corrupt later name resolution.
- `parser::Name::symbol` is mutated in many places after base name resolution; a missed adjustment can make lowering observe an outer symbol instead of a directive-private replacement.
- OpenMP implicit DSA creation is order-sensitive and depends on nested `dirContext_`, current source scope lookup, and previous DSA state. Small policy changes can alter privatization semantics across nested target/parallel/task constructs.
- Clause duplication checks use per-directive symbol tracking but also have exceptions such as OpenMP firstprivate/lastprivate and OpenACC same-kind duplicate handling. Incorrect exception logic can either reject valid code or hide conflicting clauses.
- OpenACC collapse checking walks only specific nested constructs and compiler directives; additional allowed wrapper constructs would need explicit handling.
- Common-block and equivalence-set propagation mutate shared symbol structures, so directive flags can affect symbols not directly named in the clause.
- OpenMP behavior is version-dependent, especially map defaults and affected loop depth, so tests need to cover multiple OpenMP version modes.

## Test/build signals

- This file should be built whenever Flang semantics is built with OpenACC/OpenMP parser and semantic support. Its includes require generated OpenMP enum support from `llvm/Frontend/OpenMP/OMP.h.inc`.
- Useful semantic test signals include diagnostics for duplicate OpenACC data-sharing objects, duplicate `host_data use_device` entries, OpenACC `DEFAULT(NONE)`, invalid cache/attach/detach objects, collapse loop-count errors, OpenMP `DEFAULT(NONE)`, `DEFAULTMAP(NONE)`, map-type defaults, copyin/copyprivate restrictions, namelist privatization/reduction rejection, common-block directive arguments, and threadprivate propagation through equivalence.
- The OpenMP two-pass path should be tested with sequential loop indices referenced before the associated `DoConstruct` and nested parallel/task/target constructs.
- Debug-only code under `#ifndef NDEBUG` provides `LLVM_DEBUG` dumps for symbol association and scope-source tracing, so debug builds can expose implicit DSA decisions without changing release behavior.
