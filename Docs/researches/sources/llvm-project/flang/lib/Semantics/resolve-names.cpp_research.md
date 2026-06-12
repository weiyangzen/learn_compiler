# Research: sources/llvm-project/flang/lib/Semantics/resolve-names.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f9afe10a2e6f_0001: lines 1-6870
- chunk_be8a6df0875d_0002: lines 6871-11073

## Synthesized Findings

### chunk_f9afe10a2e6f_0001 lines 1-6870

# Chunk Research: chunk_f9afe10a2e6f_0001

Source: `sources/llvm-project/flang/lib/Semantics/resolve-names.cpp`
Line range: 1-6870

## Scope Of This Chunk

This chunk contains the front half of Flang's semantic name resolver implementation. It defines the visitor hierarchy and implements most of the machinery for implicit typing, attributes, declaration type specs, scope/symbol management, module `USE` association, interfaces/generics, subprogram and `ENTRY` setup, OpenACC/OpenMP directive scoping support, and declaration/type handling through the beginning of procedure-component definition handling.

The file-level visitor design is multiple inheritance over specialized visitors:

- `BaseVisitor`: parse-tree walk dispatch, diagnostics, expression folding/evaluation helpers, intrinsic lookup, placeholder symbols.
- `AttrsVisitor`: transient attribute collection and `BIND(C)`/`PASS`/CUDA data attribute handling.
- `DeclTypeSpecVisitor`: construction and recording of `DeclTypeSpec` values from parser type specs.
- `ImplicitRulesVisitor`: `IMPLICIT` and `IMPLICIT NONE` rule parsing and per-scope rule state.
- `ArraySpecVisitor`: transient array/coarray spec collection from attributes and declarations.
- `ScopeHandler`: current-scope stack, symbol creation/lookup/replacement, implicit type application, forward-reference checks.
- `ModuleVisitor`: module/submodule setup, `USE`/`ONLY`/rename processing, access defaults.
- `GenericHandler` and `InterfaceVisitor`: generic interface state and delayed specific procedure resolution.
- `SubprogramVisitor`: subprogram/interface/statement-function/entry symbol and scope construction.
- `DeclarationVisitor`: object/procedure/type/parameter/component declaration processing.
- `ConstructVisitor`, `AccVisitor`, `OmpVisitor`, and `ResolveNamesVisitor`: declared here; some are partly implemented in this range, with substantial continuation later.

## APIs And Responsibilities

### Implicit typing APIs

`ImplicitRules` owns per-scope implicit type mappings and `IMPLICIT NONE` flags. `GetType()` returns a `DeclTypeSpec` for an identifier's initial character, considering local mappings, inherited parent mappings, default integer/real rules, and `IMPLICIT NONE(TYPE)`. `SetTypeMapping()` records letter ranges and emits duplicate mapping diagnostics.

`ImplicitRulesVisitor` bridges parser statements to `ImplicitRules`. It tracks previous `IMPLICIT`, `IMPLICIT NONE`, `IMPLICIT NONE(TYPE)`, and `PARAMETER` statement locations so ordering and duplication constraints can be diagnosed. `BeginScope()` creates map entries in `ImplicitRulesMap`; `SetScope()` switches the active implicit rule set to the inclusive program-unit scope.

### Attribute and type-spec APIs

`AttrsVisitor` uses `BeginAttrs()`/`EndAttrs()` as a scoped accumulator for declaration attributes. It detects duplicates and conflicts such as `INTENT(IN)` versus `INTENT(OUT)`, `PASS` versus `NOPASS`, `PUBLIC` versus `PRIVATE`, and `INTRINSIC` versus `EXTERNAL`. It also stores deferred `BIND(C, NAME=...)` expressions and optional CUDA data attributes until a symbol is available.

`DeclTypeSpecVisitor` and `DeclarationVisitor` produce intrinsic, character, derived, polymorphic, unlimited polymorphic, and PowerPC vector type specs. `ProcessTypeSpec()` provides a small transactional API for walking a parse-tree type spec and returning a `DeclTypeSpec`. Derived type specs are normalized/cooked, looked up in the current scope's instantiated type cache, and instantiated unless the use is recursive, forward-referenced, or inside a parameterized derived type definition.

`ArraySpecVisitor` keeps declaration-level and attribute-level array/coarray specs separate until a symbol declaration consumes them. This is important because `DIMENSION`/`CODIMENSION` may appear either as attributes or directly on an entity.

### Scope and symbol APIs

`ScopeHandler` is the central symbol API in this chunk. Important public/protected APIs include:

- `PushScope()`, `PopScope()`, and `SetScope()` for current-scope control and implicit-rule switching.
- `FindSymbol()`, `FindInScope()`, `FindInTypeOrParents()`, and `FindInScopeOrBlockConstructs()` for name lookup with special rules for derived types, implied-DO scopes, equivalence statements, and operator aliases.
- `MakeSymbol()` overloads for creating or updating symbols with typed details.
- `MakeHostAssocSymbol()` and `CopySymbol()` for host/use association support.
- `ConvertToObjectEntity()` and `ConvertToProcEntity()` for resolving `UnknownDetails`/`EntityDetails` into object or procedure entities.
- `ApplyImplicitRules()` and `GetImplicitType()` for late implicit typing.
- diagnostic helpers such as `SayAlreadyDeclared()`, `SayWithDecl()`, `Say2()`, and `SayDerivedType()`.

The `MakeSymbol()` template contains several important replacement cases: derived type symbols may coexist with generic symbols via `GenericDetails::derivedType()`, procedure pointers may occupy `GenericDetails::specific()`, replaceable forward references are updated in place, and unrecoverable conflicts are replaced by a new error-marked symbol after diagnostics.

### Module and `USE` APIs

`ModuleVisitor` resolves modules with `ModFileReader`, records intrinsic/non-intrinsic module uses, processes `ONLY`, rename, operator rename, and default `USE` imports, and creates local `UseDetails` or merged `GenericDetails` symbols.

The core `USE` merge path is `AddUse()` -> `DoAddUse()`. It handles:

- private symbol enforcement, with module-file exceptions;
- repeated use of the same ultimate symbol;
- ancestor/submodule indirect reuse;
- same-named distinct module instances;
- compatibility checks for procedures, objects, constants, derived types, namelists, and common blocks;
- generic/derived/procedure combinations permitted by Fortran;
- conversion to `UseErrorDetails` when conflicts should be diagnosed later on actual use.

`ApplyDefaultAccess()` sets implicit `PUBLIC`/`PRIVATE` on module symbols and preserves accessibility consistency between a generic and a homonymous derived type.

### Generic/interface APIs

`GenericHandler` stores pending specific-procedure references in `specificsForGenericProcs_` and reverse mappings in `genericsForSpecificProcs_`. `ResolveSpecificsInGeneric()` resolves names either locally or at end of specification part, classifies procedures, preserves use-associated specifics when needed for module-file emission, rejects invalid specific procedures, and avoids duplicates.

`InterfaceVisitor` manages a stack of interface/generic contexts. It handles abstract interfaces, `PROCEDURE` statements, standalone generic statements, pending specific resolution, and generic procedure consistency checks. `CheckGenericProcedures()` assigns function/subroutine flags to generic symbols and emits warnings for mixed function/subroutine specifics or homonymous specific procedures.

### Subprogram APIs

`FuncResultStack` defers processing function prefix type specs until result symbols exist and local declarations can be seen. It also checks consistency between previous implicit function references and later function result types.

`SubprogramVisitor` handles:

- statement functions, including disambiguation from array or pointer-valued function assignment-like parses;
- function/subroutine/interface body entry and exit;
- prefix attributes, CUDA subprogram attributes, `LAUNCH_BOUNDS`, and `CLUSTER_DIMS`;
- dummy argument creation and duplicate checks;
- `RESULT(...)` symbol creation and homonymous-result warnings;
- `ENTRY` symbols, entry result symbols, alternate returns, and global binding-name hiding;
- separate module procedure interface lookup and conversion/copying.

### Declaration APIs

`DeclarationVisitor` covers declaration statements through line 6870. It declares unknown entities, object entities, procedure entities, named constants, enumerators, intrinsic/external procedures, CUDA attributes, type parameters, derived types, parent components, data components, fill components, and begins procedure component handling.

Important declaration flows include:

- `BeginDecl()`/`EndDecl()` coordinate type-spec, array-spec, and attribute accumulators.
- `DeclareEntity<T>()` checks conflicts between use-associated names, module/internal procedures, objects, procedures, and forward references.
- `DeclareUnknownEntity()` delays object/procedure classification unless array specs or attributes force it.
- `DeclareObjectEntity()` applies explicit type, array/coarray shape, bind name, scalar-use warnings, and duplicate dimension diagnostics.
- `DeclareProcEntity()` handles explicit interfaces, procedure pointer/generic coexistence, recursive interface cycles, function flagging, `PASS`, and bind names.
- `Pre(DerivedTypeDef)` manually walks children so recursive component references and type parameters are handled in the required order.
- `Post(DerivedTypeStmt)` creates the derived type scope, resolves `EXTENDS`, creates the parent component, and predeclares type parameters to shadow outer names.
- `Pre(DataComponentDefStmt)` walks component attributes before the type spec so `POINTER`/`ALLOCATABLE` can allow forward references to derived types.

## Control Flow

The file builds a layered parse-tree visitor. `ResolveNamesVisitor` derives from all specialized visitors and exposes selected `Pre`/`Post` overloads via `using` declarations. `BaseVisitor::Walk()` delegates to `parser::Walk(x, *this_)`, so each parse-tree node dispatches into the most specific visible handler.

Scope control is stack-like but tied to semantic `Scope` objects. `PushScope()` updates `currScope_`, initializes implicit rules for program-unit-like scopes, and may create placeholder scope-name symbols. `PopScope()` converts still-unknown symbols to object entities, applies CUDA implicit device attributes for block scopes in device subprograms, pops deferred function-result state, and restores the parent or hermetic/global scope.

Declaration control is mostly two-phase. Visitors first collect attrs/type/shape, then consume them when a name node is seen. Some work is deliberately deferred: function prefix types wait for result symbols, generic specifics may wait until the end of the specification part, named constant initialization walks after symbol setup, and BIND language binding for subprograms is deferred until local names are visible.

Module `USE` control first locates the used module in `Pre(UseStmt)`, then handles explicit only/rename nodes during traversal, and finally in `Post(UseStmt)` imports all remaining public names and common blocks for non-ONLY uses. Conflict resolution is centralized in `DoAddUse()`.

Derived type control is explicitly non-default traversal: `Pre(DerivedTypeDef)` walks the type statement, parameter definitions, private/sequence statements, component declarations, optional type-bound procedure part, and end statement in a custom order, then marks the type no longer forward-referenced and pops the derived type scope.

OpenACC/OpenMP control in this range creates directive/clause scopes and resolves special directive-local names. OpenACC `use_device` may copy symbols and clone derived type specs for CUDA use-device component paths. OpenMP handles mapper/reduction declarations manually because their type information and clauses require non-default traversal order.

## State

Key mutable state in this chunk:

- `ImplicitRulesMap`: maps `Scope *` to implicit rules and is shared across visitor traversal.
- `AttrsVisitor::attrs_`, `cudaDataAttr_`, `bindName_`, `passName_`, `isCDefined_`: transient declaration attribute state.
- `DeclTypeSpecVisitor::state_`: expected type-spec flag, current `DeclTypeSpec`, derived category, forward-reference allowance, original PDT kind parameter.
- `ArraySpecVisitor` specs: current `arraySpec_`/`coarraySpec_` plus attribute-carried `attrArraySpec_`/`attrCoarraySpec_`.
- `FuncResultStack::stack_`: active function result metadata.
- `ScopeHandler::currScope_`, `specPartState_`, `deferred_`, `earlyDeclaredDummyArguments_`, `inSpecificationPart_`, `deferImplicitTyping_`, `skipImplicitTyping_`, `inEquivalenceStmt_`.
- `ModuleVisitor` use state: `useModuleScope_`, `useRenames_`, `useOnly_`, `intrinsicUses_`, `nonIntrinsicUses_`, `prevAccessStmt_`.
- `GenericHandler` pending generic-specific maps.
- `InterfaceVisitor::genericInfo_` stack.
- `SubprogramVisitor::misparsedStmtFuncFound_`.
- `DeclarationVisitor`: `objectDeclAttr_`, `charInfo_`, `derivedTypeInfo_`, `interfaceName_`, `genericBindings_`, `enumerationState_`, `inOldStyleParameterStmt_`, `checkIndexUseInOwnBounds_`, `isVectorType_`, `mustBeScalar_`.
- `OmpVisitor::declaratives_`: active declarative construct stack for mapper/reduction details.

## Dependencies

This chunk depends heavily on Flang parser, semantics, and evaluate infrastructure:

- Parser tree types and walking: `flang/Parser/parse-tree.h`, `parse-tree-visitor.h`, `tools.h`, OpenMP parser utilities.
- Semantic model: `Scope`, `Symbol`, details variants, attrs, types, program tree, semantic context, module files, OpenMP/OpenACC utilities.
- Evaluation/folding: `AnalyzeExpr`, `EvaluateIntExpr`, `evaluate::Fold`, `evaluate::DynamicType`, procedure characteristics, initialization checks, shape/type helpers.
- Name-resolution utilities from `resolve-names-utils.h`, including generic spec information, declaration mapping helpers, derived-type cloning for use-device, and symbol comparison utilities.
- Module I/O via `ModFileReader`.
- Target/language options via `SemanticsContext`, including CUDA, PPC vector support, unsigned support, language feature warnings, and intrinsic tables.
- LLVM support utilities such as `ArrayRef`, `SmallVector`, `StringSwitch`, and raw streams.

## Risks And Edge Cases

- The visitor hierarchy relies on virtual inheritance and many `using` declarations. Adding a `Pre`/`Post` overload can accidentally hide another visitor's overload or change parse-tree traversal behavior.
- `MakeSymbol()` and `DoAddUse()` mutate symbol details in place, erase/reinsert symbols, and sometimes keep wrapper symbols around generics. These paths are fragile because parser names may already point at symbols.
- `USE` conflict handling has many compatibility cases. Changes to symbol details, generic representation, or module-file output can break one of the generic/derived/procedure merge cases.
- Function result typing is intentionally deferred. Calling `ApplyImplicitRules()` or converting entity details at a new point can trigger `FuncResultStack::CompleteTypeIfFunctionResult()` earlier than expected.
- Implicit typing state uses the inclusive program-unit scope, while construct scopes may skip new implicit-rule creation. Scope-kind changes can affect `IMPLICIT NONE` behavior.
- Derived type definitions depend on custom traversal order. Default-walking new parse-tree children inside derived type definitions may break recursive component, PDT, or parent-component handling.
- OpenACC `use_device` mutates parser name symbols after resolution and clones derived type specs for component paths. This is sensitive to aliasing and to any later code that assumes component symbols still refer to the original type scope.
- PowerPC vector type support assumes builtin module/type symbols exist and uses `common::die()` on internal absence, so target/module setup failures are fatal.
- The requested chunk ends at line 6870 on the signature of `DeclarationVisitor::Post(const parser::ProcComponentDefStmt &)`. Its body is outside this chunk, so `interfaceName_` cleanup for procedure component definitions is only partially visible here.

## Unresolved Cross-Chunk References

- `DeclarationVisitor::Post(const parser::ProcComponentDefStmt &)` begins at line 6870 and continues in the next chunk.
- Procedure pointer initializer, procedure interface, and procedure declaration handling (`Pre(ProcPointerInit)`, `Post(ProcInterface)`, `Post(ProcDecl)`) are declared in this chunk but implemented after the boundary.
- Type-bound procedure part, type-bound binding checks, final procedures, type-bound generics, DEC structures/unions, allocate/structure constructors, namelists, common/equivalence/save checking, and many designator/name resolution helpers are declared here but implemented later.
- `ConstructVisitor` is declared here but most construct resolution implementations, selector association handling, and execution-part skimmers are later.
- `ResolveNamesVisitor` orchestration methods for specification parts, imports, executable calls, compiler directives, program tree traversal, and final `ResolveNames()` entry points are declared here but implemented later.
- Initialization helpers (`Initialization`, `PointerInitialization`, `NonPointerInitialization`, `LegacyDataInitialization`) are declared here and used by visible declaration code, but their implementations are later.
- `CheckBindings`, `FinishNamelists`, `CheckCommonBlocks`, `CheckSaveStmts`, `CheckEquivalenceSets`, `ResolveDerivedType`, `ResolveExtendsType`, `MakeTypeSymbol`, `OkToAddComponent`, `GetParamValue`, `SetType`, and locality/designator helpers are referenced in this chunk and implemented after the line range.


### chunk_be8a6df0875d_0002 lines 6871-11073

# Chunk Research: chunk_be8a6df0875d_0002

Source: `sources/llvm-project/flang/lib/Semantics/resolve-names.cpp`  
Line range: 6871-11073

## Scope

This chunk covers the latter half of Flang semantic name resolution. It starts inside `DeclarationVisitor` procedure declaration handling, then covers derived type binding finalization, DEC STRUCTURE handling, namelist/common/equivalence/save processing, derived type and component lookup helpers, construct scope/association resolution, execution-part skimmers, call/procedure resolution, module accessibility, specification-part orchestration, deferred initializer/binding checks, whole-program/module ordering, and the public `ResolveNames()` entry points.

## APIs and Entry Points

- `DeclarationVisitor::Pre/Post` handlers in this range cover procedure pointer initialization, procedure declarations, type-bound procedure parts/statements, final procedures, type-bound generics, DEC `STRUCTURE`, `UNION` TODO, structure fields, `ALLOCATE`, structure constructors, Cray based pointers, namelists, common blocks, equivalence, save statements, CUF kernel do constructs, and name/designator resolution helpers.
- Derived-type helpers include `ResolveDerivedType()`, `ResolveExtendsType()`, `NoteInterfaceName()`, `CheckExplicitInterface()`, `MakeTypeSymbol()`, `OkToAddComponent()`, and `GetParamValue()`.
- Initialization helpers include `Initialization()`, overloads of `PointerInitialization()`, `CheckRank()`, `CheckNonPointerInitialization()`, `NonPointerInitialization()`, and `LegacyDataInitialization()`.
- `ConstructVisitor` APIs resolve concurrent index names, locality specs, implied-DO scopes, DATA statement object marking, block/forall/do scopes, ASSOCIATE/CHANGE TEAM/SELECT TYPE/SELECT RANK association entities, construct names, and selector-derived type/attributes.
- `ExecutionPartSkimmerBase`, `ExecutionPartAsyncIOSkimmer`, and `ExecutionPartCallSkimmer` are local helper visitors used to skim execution subtrees for hidden names, async I/O implicit attributes, and procedure calls before normal execution resolution.
- `ResolveNamesVisitor` APIs in this range include call handling, import processing, specification-part walking, early declaration prepasses, generic/common/object symbol creation, final specification checks, statement-function analysis, pointer assignment/designator handling, compiler directive handling, program/program-unit traversal, scope-tree construction, deferred checks, execution-part resolution, and public `ResolveNames()` / `ResolveSpecificationParts()` entry points.
- `ModuleVisitor::Pre(AccessStmt)` and `SetAccess()` handle module `PUBLIC`/`PRIVATE` accessibility.

## Control Flow

- Procedure declaration flow records procedure interface names in `interfaceName_`, creates procedure entities with `DeclareProcEntity()`, applies `SAVE`, `EXTERNAL`, component-private defaults, CUDA data attributes, derived-type component registration, and possible specific-procedure tracking.
- Type-bound procedure flow is two phase. The first visit creates binding/generic symbols and stores generic binding-name pairs in `genericBindings_`; `Post(TypeBoundProcedurePart)` later resolves specifics against the type and parents, detects duplicate specifics, and populates `GenericDetails`. `DeferredCheckVisitor` later checks explicit interfaces and non-deferred binding legality.
- Specification statements use deferred queues in `specPartState_`: namelist groups are recorded then finished by `FinishNamelists()`, equivalence sets are stored then resolved in `CheckEquivalenceSets()`, and `SAVE` names/common blocks are accumulated then checked in `CheckSaveStmts()`.
- `Pre(SpecificationPart)` establishes a fresh `SpecificationPartState`, walks accelerator/OpenMP/directive/use/import/implicit/declaration sections in standard-sensitive order, performs prepasses for early dummy typing, generic creation, common blocks, and targets, then calls `FinishSpecificationPart()`.
- `ResolveSpecificationParts(ProgramTree&)` builds scopes top-down, adds child subprogram names, resolves each node's specification part, recursively processes child specifications, skims execution parts for procedure calls and async I/O attributes, closes the node scope, and applies implicit typing/CUDA/default-save postprocessing to symbols.
- `FinishSpecificationParts()` performs deferred pointer/non-parameter initializers, component default initializers, explicit interface checks, non-deferred type-bound binding checks, DATA designator resolution, and parameterized derived type instantiation finishing before execution parts are resolved.
- `ResolveExecutionParts()` re-enters each program-tree scope, walks execution parts, finishes namelists, reapplies module default accessibility for newly added names, pops the scope, and recurses into child nodes.
- `Pre(Program)` optionally topologically reorders module program units when a later module is used earlier in the same compilation unit; otherwise normal parse order is used. It diagnoses duplicate module definitions and module dependency cycles.
- The top-level `ResolveNames()` creates a per-run `ImplicitRulesMap`, stores it in `sharedImplicitRulesMap`, walks the program, and returns whether fatal errors occurred. The sibling-procedure `ResolveSpecificationParts(context, subprogram)` entry reuses or creates the shared implicit rules map and resolves only the referenced module procedure's specification parts.

## State

- `derivedTypeInfo_` tracks current derived-type/DEC STRUCTURE context: parent `EXTENDS`, default private components/bindings, whether `CONTAINS` was seen, sequence status, current type symbol, and DEC STRUCTURE mode.
- `interfaceName_` holds the active procedure interface name while visiting procedure declarations.
- `genericBindings_` maps type-bound generic symbols to unresolved specific binding names until the type-bound procedure part ends.
- `specPartState_` carries per-specification-part deferred state: namelist groups, equivalence sets, save info, common block object tracking, declare-target names, and forward references used by helpers outside this chunk.
- `checkIndexUseInOwnBounds_`, `deferImplicitTyping_`, `inSpecificationPart_`, and `inEquivalenceStmt_` alter name creation and diagnostics for implied-DO bounds, deferred initializer walks, specification expressions, and equivalence processing.
- `ConstructVisitor` maintains `associationStack_` and `currentAssociation_` for ASSOCIATE, CHANGE TEAM, SELECT TYPE, and SELECT RANK selector/name state.
- `ExecutionPartSkimmerBase` maintains a lightweight nested-scope stack of hidden local names, `IMPORT ONLY/NONE` filters, `USE` without `ONLY`, and block depth, independent of real semantic scopes.
- `ExecutionPartAsyncIOSkimmer` tracks `inAsyncIO_` and `asyncIONames_`; `ExecutionPartCallSkimmer` delegates procedure marking to a `ResolveNamesVisitor`.
- `sharedImplicitRulesMap` is a static pointer used to share implicit typing rules between the normal full-program resolver and on-demand module procedure specification resolution.

## Dependencies

- Parser node APIs from `parser::*` dominate traversal (`ProcDecl`, `TypeBoundProcedureStmt`, `SpecificationPart`, `ProgramTree`, `ProgramUnit`, `Designator`, etc.).
- Semantic model dependencies include `Scope`, `Symbol`, `Details` variants, `Attrs`, `DerivedTypeDetails`, `GenericDetails`, `ProcEntityDetails`, `ObjectEntityDetails`, `HostAssocDetails`, `NamelistDetails`, `CommonBlockDetails`, `AssocEntityDetails`, and `SubprogramDetails`.
- Expression/evaluation dependencies include `EvaluateExpr`, `AnalyzeExpr`, `FoldExpr`, `evaluate::DynamicType`, `evaluate::GetAttrs`, `evaluate::ExpressionAnalyzer`, `DataInitializations`, `AccumulateDataInitializations`, and `ConvertToInitializers`.
- Many correctness checks rely on helpers defined elsewhere in the file or other semantic units: `DeclareProcEntity`, `DeclareObjectEntity`, `ConvertToObjectEntity`, `ConvertToProcEntity`, `ApplyImplicitRules`, `MakeHostAssocSymbol`, `CheckUseError`, `CheckImports`, `CheckGenericProcedures`, `CheckPossibleBadForwardRef`, `SetPassNameOn`, `CanBeTypeBoundProc`, `FindInTypeOrParents`, `FindComponent`, `BeginSubprogram`, `EndSubprogram`, `BeginModule`, `BeginSubmodule`, and OpenACC/OpenMP resolution.
- Language feature and warning behavior depends on `SemanticsContext`, `LanguageFeature`, `UsageWarning`, target characteristics, CUDA builtins, PPC builtins, intrinsic procedure tables, and folding context.

## Risks and Edge Cases

- A lot of logic is deliberately deferred. Initializers, type-bound binding legality, equivalence sets, namelists, and DATA designators are not fully resolved when first seen, so incorrect ordering changes can produce wrong host association, bogus `IMPLICIT NONE` errors, or missed forward references.
- Procedure names can be accepted temporarily as derived types, associating entities, or object entities to recover from parse ambiguities such as structure constructors and array references. Later expression semantics must disambiguate them.
- `NameIsKnownOrIntrinsic()` may create symbols for unrestricted specific intrinsics, including inferred result types and PURE/ELEMENTAL attributes; this has side effects during what looks like a query.
- `ResolveName()` may create new implicit local or host-associated symbols, reject inaccessible host imports, convert dummies/common objects, note uplevel references, and emit implied-DO self-bound diagnostics. It is a high-risk central path.
- `ExecutionPartSkimmerBase` approximates nested scoping and hiding without full resolution. Its `USE` without `ONLY` behavior intentionally stops hiding analysis, so async I/O and call skimming are conservative.
- `ResolveSpecificationParts()` closes scopes before post-walk implicit typing and CUDA/device/default-save finalization. Later code must not assume every symbol is finalized before `EndScopeForNode()`.
- Module reordering in `Pre(Program)` only handles modules in the same compilation unit and reports cycles manually; non-module units are walked after reordered modules.
- `DeferredCheckVisitor` temporarily switches resolver scope into derived-type scopes while walking type definitions. Misbalanced scope restore would affect subsequent checks.
- Parameterized derived type instantiation finishing clones/folds pointer default initializer expressions under a PDT folding context; validation is intentionally postponed to declaration checking.
- Several TODOs remain visible: `UNION` support, some component-initializer constraint coverage, interface-block equivalence warning, BLOCK instantiation handling, and global compiler directives.

## Unresolved Cross-Chunk References

- The start of this chunk continues after code that sets and resets declaration attributes, CUDA data attributes, and `interfaceName_`; the earlier chunk defines many declaration visitor `Pre` handlers and helper implementations used here.
- `SpecificationPartState`, visitor class declarations, and many private helper declarations are above this chunk, including the exact shape of deferred state and the inheritance stack of `ResolveNamesVisitor`.
- `ProgramTree::Build`, `BeginScopeForNode()` collaborators, subprogram/module scope creation, use association collection, OpenACC/OpenMP visitors, and default access application are defined outside this chunk.
- Later semantic phases outside this file validate procedure compatibility, type-bound binding characteristics, DATA initialization/storage association, pointer target legality, and ambiguous function-reference/structure-constructor resolution.
- The report does not cover the earlier definitions of generic resolution helpers, implicit rules visitor behavior, import/use collection internals, CUDA/OpenACC symbol-copy details outside this range, or final semantic checking passes.

