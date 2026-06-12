# Research: sources/llvm-project/flang/lib/Semantics/tools.cpp

## Purpose

`tools.cpp` is a broad semantic utility library used by checkers, name resolution, runtime type-info generation, and lowering-facing analyses. It provides scope containment search, procedure and symbol classification, intrinsic/defined operation checks, expression/assignment extraction from parse nodes, derived-type component traversal, finalization/destruction/initialization predicates, image-control statement detection, CUDA/OpenACC helpers, accessibility checks, parameter ordering, derived-type instantiation, label-enforcement helpers, and common name utilities.

The file centralizes semantic predicates that would otherwise be duplicated across checkers.

## Important APIs/Data Structures

- Scope navigation:
  - `GetTopLevelUnitContaining()`, `FindModuleContaining()`, `FindModuleOrSubmoduleContaining()`, `FindModuleFileContaining()`, `GetProgramUnitContaining()`, `GetProgramUnitOrBlockConstructContaining()`, `FindPureProcedureContaining()`, `FindOpenACCConstructContaining()`
- Operation/type predicates:
  - `IsDefinedAssignment()`, `IsIntrinsicRelational()`, `IsIntrinsicNumeric()`, `IsIntrinsicLogical()`, `IsIntrinsicConcat()`, `IsGenericDefinedOp()`, `IsDefinedOperator()`, `MakeOpName()`
- Association/visibility:
  - `IsUseAssociated()`, `FollowHostAssoc()`, `IsHostAssociated()`, `IsHostAssociatedIntoSubprogram()`, `FindExternallyVisibleObject()`, `IsAccessible()`, `CheckAccessibleSymbol()`
- Procedure helpers:
  - `FindInterface()`, `FindSubprogram()`, `FindOverriddenBinding()`, `FindGlobal()`, `ClassifyProcedure()`, `IsExternal()`, `IsModuleProcedure()`, `FindSeparateModuleSubprogramInterface()`, `CanBeTypeBoundProc()`
- Type/derived-type helpers:
  - `FindParentTypeSpec()` overloads, `FindOrInstantiateDerivedType()`, `OrderParameterNames()`, `OrderParameterDeclarations()`, `GetDtvArgDerivedType()`, `HasDefinedIo()`
- Initialization/finalization/destruction:
  - `HasDeclarationInitializer()`, `IsInitialized()`, `IsDestructible()`, `FinalsForDerivedTypeInstantiation()`, `IsFinalizable()`, `HasImpureFinal()`, `MayRequireFinalization()`, `MayHaveDefinedAssignment()`, `IsAutomaticallyDestroyed()`
- Parse/evaluate extraction:
  - `GetExprHelper::Get()` overloads, `GetAssignment()` overloads, `ToArraySpec()`
- Component traversal:
  - `ComponentIterator<ComponentKind>::const_iterator::Increment()`
  - finder helpers for coarray, pointer, event/lock, notify, allocatable, polymorphic allocatable, immediate, and ultimate components
- Parallel/runtime-related helpers:
  - `IsImageControlStmt()`, `GetImageControlStmtCoarrayMsg()`, `GetImageControlStmtLocation()`, `HasCoarray()`
  - CUDA helpers such as `FindCUDADeviceContext()`, `IsDeviceAllocatable()`, `HasCUDAComponent()`, `GetCUDADataAttr()`, `CanCUDASymbolBeGlobal()`
- Miscellaneous:
  - `LabelEnforce` post hooks and diagnostics
  - `GetCommonBlockObjectName()`, `GetModuleOrSubmoduleName()`, `HadUseError()`, `AreSameModuleSymbol()`, `CouldBeDataPointerValuedFunction()`, `WarnOnDeferredLengthCharacterScalar()`

Key data structures include `Scope`, `Symbol`, `DerivedTypeSpec`, `DeclTypeSpec`, `GenericDetails`, `ProcBindingDetails`, `SubprogramDetails`, `ObjectEntityDetails`, parser executable/action statement variants, `SomeExpr`, `evaluate::DynamicType`, `evaluate::characteristics`, `ComponentIterator`, `EquivalenceSet`, and `SymbolVector`.

## Control Flow

Many helpers follow a common pattern:

1. Normalize symbols through `GetUltimate()`, `ResolveAssociations()`, `FollowHostAssoc()`, or `GetAssociationRoot()`.
2. Inspect detail variants or attributes.
3. Recurse through scopes, parent derived types, procedure interfaces, generic specifics, or component iterators.
4. Return a conservative predicate, optional diagnostic text, or selected symbol.

Component traversal uses a stack of component-path nodes:

1. Start from a derived type.
2. Walk declared component names and parent components.
3. Depending on `ComponentKind`, visit direct, ordered, ultimate, potential, scope, or pointer-inclusive components.
4. Descend through nested derived-type components unless the specific traversal mode says to stop.

Image-control detection uses a visitor over executable/action statement parse variants and special-cases coarray allocation/deallocation, `MOVE_ALLOC` of a coarray, and `STOP`.

Finalization and assignment checks recurse through derived-type components with visited sets to avoid infinite loops on recursive types.

## Dependencies

- Parser tools, dump support, messages, and parse tree variants.
- Semantic `scope.h`, `symbol.h`, `semantics.h`, `tools.h`, and `type.h`.
- Evaluation characteristics, expressions, symbol collection, dynamic type compatibility, shapes, and folding context.
- Common utilities for variants, indirection, Fortran definitions, and LLVM raw streams.

## Integration Points

- `semantics.cpp` uses helper functions for warnings, common block object naming, and function/local variable initialization checks.
- `runtime-type-info.cpp` uses finalization, defined assignment, component traversal, parameter ordering, and defined I/O helpers to build descriptors.
- `rewrite-parse-tree.cpp` uses pointer-valued-function and symbol classification helpers for ambiguous syntax repair.
- Most semantic checker files in the same directory include these predicates to enforce Fortran constraints without reimplementing symbol traversal.
- Lowering-facing decisions depend on helpers like `GetStorageAssociations()`, `GetCUDADataAttr()`, `IsAutomaticallyDestroyed()`, and runtime defined I/O queries.

## Risks

- This file is high fan-out. A small change to a predicate can alter many semantic diagnostics and lowering decisions.
- Several helpers must be conservative under earlier semantic errors; aggressive `CHECK`s or `DEREF`s require callers to avoid invalid symbols or contexts.
- Recursive derived-type traversal needs visited sets and component-kind stop rules; mistakes can cause infinite recursion, missed components, or exponential walks.
- Accessibility and host/use association rules are subtle, especially for modules, submodules, intrinsic module files, and structure constructors.
- Procedure classification depends on a combination of attrs, detail variants, owner scope kind, statement functions, and interfaces. Misclassification affects external/module/internal procedure semantics.
- `GetExprHelper` can intentionally crash on missing analysis when configured to do so; pass ordering must guarantee typed expressions exist before such calls.

## Test/Build Signals

- Build signal: parser variant, symbol detail, or checker API changes commonly require updates here.
- Semantic tests should cover defined assignment/operator checks, host/use association, PURE procedure containment, COMMON/equivalence storage associations, procedure classification, finalization/destruction, PDT parameter ordering, type-bound procedure overrides, accessibility errors, image-control statements, coarray components, CUDA data attributes, OpenACC routine directives, defined I/O, and component iterator behavior.
- Runtime/lowering tests can expose regressions in automatic destruction, runtime type info flags, common block object names, and non-TBP defined I/O handling.
