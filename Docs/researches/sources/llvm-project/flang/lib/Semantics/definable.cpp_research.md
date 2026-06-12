# Research: sources/llvm-project/flang/lib/Semantics/definable.cpp

## Purpose
This file explains why a symbol or expression is not definable in a given semantic context. It enforces Fortran restrictions around assignment targets, pointer definitions, PURE procedures, protected/use-associated entities, vector subscripts, coindexed objects, CUDA device contexts, finalization, and allocation/deallocation-related cases.

## Important APIs/data structures
The exported APIs are the overloads of `WhyNotDefinable(...)` for `Symbol` and `evaluate::Expr<evaluate::SomeType>`, plus `WhyBaseObjectIsSuspicious(const Symbol &, const Scope &)`.

Important helpers include `BlameSymbol()` for diagnostics with declaration attachments, `IsPointerDummyOfPureFunction()`, `CheckDefinabilityInPureScope()`, `DefinesComponentPointerTarget()`, `WhyNotDefinableBase()`, and `WhyNotDefinableLast()`. `DuplicatedSubscriptFinder` traverses evaluate expressions to detect repeated values in constant vector subscripts.

The main state input is `DefinabilityFlags`, which controls acceptance of vector subscripts, duplicate subscripts, pointer definitions, allocatable-as-pointer behavior, sourced allocation, pure-polymorphic exceptions, definition noting, event/lock/notify type acceptance, deallocation checks, and warning-only impure finalization.

## Control flow
For symbols, `WhyNotDefinable()` first checks the base symbol conditions through `WhyNotDefinableBase()`, then checks the last symbol or component through `WhyNotDefinableLast()`. Fatal diagnostics take precedence over nonfatal warnings.

For expressions, the function extracts a data reference when possible. It handles vector subscripts according to flags, including duplicate detection and possible portability warnings for non-elemental finalization. It rejects coindexed definitions in pure subprograms, then delegates to data-reference checks. Non-data-reference paths handle null pointers, pointer definitions of procedure designators, and general non-variable expressions.

Base checks recursively unwrap construct association, reject expression associations and vector-subscript associations, note definitions unless suppressed, enforce protected and `INTENT(IN)` restrictions, validate PURE procedure visibility and host/use/common restrictions, and apply CUDA device-context constraints. Last-symbol checks handle pointer/allocatable eligibility, event/lock/notify components, impure final procedures, and polymorphic allocatable components in pure contexts.

## Dependencies
The implementation depends on evaluate expression and traversal tools, semantic tools for association, purity, visibility, CUDA attributes, pointer/allocatable/procedure properties, finalization metadata, and parser message construction. It also uses language feature and usage warning controls from `SemanticsContext`.

## Integration points
These utilities are used by semantic checks that need to decide whether an assignment target, allocation target, pointer target, finalization target, or deallocation candidate is legal. Returned `parser::Message` values are designed to be attached as explanatory diagnostics by callers.

## Risks
The logic is intentionally flag-sensitive; incorrect flag combinations can change a hard error into acceptance or warning. Recursive association unwrapping must preserve whether the target is a whole symbol and whether a component pointer target is being defined. Vector-subscript finalization warnings depend on derived-type final procedure discovery and rank matching. CUDA checks depend on correct scope/device-context classification.

## Test/build signals
Tests should cover assignment to constants, protected use-associated objects, `INTENT(IN)` dummies, construct-associated expressions, vector subscripts with and without duplicate elements, pointer assignment versus target definition, allocatable sourced allocation, pure subprogram host/use/common/external visibility restrictions, coindexed objects in pure procedures, impure final procedures, polymorphic components in pure contexts, event/lock/notify types, procedure pointer targets, null pointer definitions, and CUDA device data restrictions. Build signals are successful compilation against evaluate traversal and semantic tool APIs.
