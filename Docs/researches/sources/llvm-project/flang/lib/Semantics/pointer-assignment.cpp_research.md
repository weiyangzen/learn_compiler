# Research: sources/llvm-project/flang/lib/Semantics/pointer-assignment.cpp

## Purpose

`pointer-assignment.cpp` performs semantic validation for Fortran pointer assignment, pointer dummy argument association, structure constructor pointer components, and initial data pointer targets. It checks both object pointer and procedure pointer cases, including definability, target validity, type/rank compatibility, contiguity, volatility, bounds remapping, pure-procedure restrictions, and initialization constraints.

## Important APIs/Data Structures

- Public entry points implement declarations from `pointer-assignment.h`: three overloads of `CheckPointerAssignment`, `CheckStructConstructorPointerComponent`, and `CheckInitialDataPointerTarget`.
- `PointerAssignmentChecker` is the internal stateful validator. It stores `SemanticsContext`, `Scope`, diagnostic source/description, optional LHS symbol, optional `TypeAndShape`, optional characterized procedure, and flags for contiguous, volatile, bounds remapping, assumed rank, RHS pointer actual argument, `IGNORE_TKR`, and pointer-component LHS.
- It uses `evaluate::characteristics::TypeAndShape`, `Procedure`, `FunctionResult`, and `DummyDataObject` to compare data and procedure pointer compatibility.
- `CheckPointerBounds` validates pointer assignment bounds specs/remapping and returns whether the assignment is a bounds-remapping case.

## Control Flow

For normal pointer assignment, `CheckPointerAssignment(context, assignment, scope)` first calls `CheckPointerBounds`, then calls the expression overload. The expression overload finds the LHS pointer symbol, initializes `PointerAssignmentChecker` from its type and attributes, updates volatility from the base object, sets bounds/assumed-rank state, checks the left-hand side, checks the right-hand side, and deliberately avoids short-circuiting so both sides can emit diagnostics.

`CheckLeftHandSide` uses `WhyNotDefinable` with `PointerDefinition`, rejects assumed-rank LHS expressions, and rejects coindexed LHS expressions. RHS checking first rejects vector-subscript sections and coindexed targets, then dispatches by evaluated expression variant. Designators are checked for named target entities, target/pointer attributes, type/rank compatibility, coarray volatility rules, unlimited polymorphic exceptions, and volatility warnings. Function references must produce pointer results of the correct kind and compatible type/shape. Procedure designators and procedure references go through procedure characterization and `evaluate::CheckProcCompatibility`.

After target-specific checks, data pointer assignments in pure procedures are checked for externally visible targets or suspicious base objects. CONTIGUOUS pointers require known contiguous targets or emit warnings/errors depending on actual-argument context. Undefinable targets can produce a usage warning with attached reason. Initialization checks first require `evaluate::IsInitialDataTarget`, then reuse normal pointer-assignment checks.

## Dependencies

The file depends on `definable.h`, semantic tools, expression analysis/folding/type utilities, parser messages and parse-tree visitors, evaluation characteristics and compatibility routines, LLVM raw streams for expression rendering, and common utilities for scoped restoration and cloning. It uses many semantic predicates such as `IsProcedure`, `IsAssumedRank`, `FindPureProcedureContaining`, `FindExternallyVisibleObject`, `WhyBaseObjectIsSuspicious`, `GetIgnoreTKR`, and type extensibility helpers.

## Integration Points

- Assignment semantic analysis calls the `evaluate::Assignment` overload for pointer assignment statements.
- Declaration checking and data initialization paths use the expression and initial-data overloads for pointer component defaults and DATA-like initialization.
- Call checking uses the `DummyDataObject` overload for pointer dummy argument association, including `IGNORE_TKR` and pointer-actual handling.
- Structure constructor expression analysis uses `CheckStructConstructorPointerComponent` to enforce pointer component target rules, especially in pure procedures.
- Diagnostics are routed through the folding context and `SemanticsContext::Warn`, with declarations attached when an LHS or RHS symbol is available.

## Risks

- The checker has several mode flags that alter compatibility rules. Bounds remapping, assumed rank, RHS pointer actual arguments, and `IGNORE_TKR` combinations must be set correctly by each public entry point.
- Procedure pointer and object pointer paths share one checker but have different validity rules; accidental characterization of the wrong side can produce misleading diagnostics.
- Some warnings return `false` only when the warning is emitted. Warning policy can therefore affect the boolean result seen by callers.
- Pure-procedure restrictions distinguish pointer components from ordinary pointer assignments and rely on externally visible object detection.
- `CheckPointerBounds` folds size expressions opportunistically. If shape or integer folding is unavailable, some size diagnostics are skipped while other checks continue.
- Compatibility exceptions for unlimited polymorphic targets and non-extensible derived pointers are narrow; changes to type rules need careful conformance tests.

## Test/Build Signals

Useful tests cover pointer assignment to NULL, non-target objects, target/pointer objects, array sections with vector subscripts, coindexed LHS/RHS, bounds specs and bounds remapping, rank mismatch, type mismatch, unlimited polymorphic targets, CONTIGUOUS warnings/errors, VOLATILE coarrays, pure-procedure target restrictions, procedure pointer compatibility, statement-function rejection, binding-as-procedure portability diagnostics, dummy pointer actual arguments, `IGNORE_TKR`, structure constructor pointer components, and initial data targets. Build signals include drift in `evaluate::characteristics` APIs and semantic helper signatures.
