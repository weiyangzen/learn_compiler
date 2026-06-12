# Research: sources/llvm-project/flang/lib/Evaluate/call.cpp

## Purpose

`call.cpp` implements core call-expression support: actual arguments, procedure designators, specific intrinsic descriptors, and procedure references. It provides type, rank, name, purity, elemental, simplicity, and character length queries used by semantic checking and folding.

## Important APIs and Data Structures

- `ActualArgument` wraps expression arguments, assumed-type dummies, alternate-return labels, keywords, and argument attributes.
- `ActualArgument::AssumedType` records a `TYPE(*)` dummy symbol and exposes its rank.
- `SpecificIntrinsic` stores an intrinsic name plus procedure characteristics.
- `ProcedureDesignator` represents a symbol, component procedure, or specific intrinsic.
- `ProcedureRef` combines a procedure designator with actual arguments and implements result `LEN()` and `Rank()`.

## Control Flow

`ActualArgument` constructors populate a variant and later query type and rank by unwrapping expressions or assumed-type symbols. `ProcedureDesignator` resolves symbols through direct symbols, procedure components, interfaces, procedure bindings, subprogram details, or intrinsic characteristics. Result type and rank are derived from intrinsic function results when present, otherwise from the resolved symbol. `ProcedureRef::LEN()` has a special path for `REPEAT`, then falls back to the designator result length when it is actually constant; `Rank()` implements elemental rank propagation from array actual arguments.

## Dependencies

This file depends on Evaluate call, characteristics, expression, check-expression, and tools headers plus semantics symbols and Fortran support utilities. It uses semantic helpers such as `IsElementalProcedure`, `IsPureProcedure`, and `IsSimpleProcedure` through included interfaces.

## Integration Points

Procedure designators are consumed by characteristic extraction, intrinsic folding, specification-expression checks, and lowering of calls. The `REPEAT` length shortcut integrates call argument values with character expression length analysis. Elemental rank propagation feeds shape checking and array-valued expression handling.

## Risks

Procedure symbols can be routed through interfaces, bindings, and components; missed cases can misclassify purity or rank. `ProcedureRef::LEN()` only handles a conservative subset of length expressions, so some safe length relationships remain unf folded. Elemental rank uses the first present array actual rank, so invalid mixed-rank elemental calls must be caught elsewhere.

## Test and Build Signals

Relevant tests include intrinsic and user procedure calls, procedure pointer components, elemental calls with scalar and array actuals, `REPEAT` result length, intrinsic function result type queries, alternate returns, and assumed-type actuals. Build signals are successful linkage for `ActualArgument`, `ProcedureDesignator`, `SpecificIntrinsic`, and `ProcedureRef` methods used across Evaluate.
