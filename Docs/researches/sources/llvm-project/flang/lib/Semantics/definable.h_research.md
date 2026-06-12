# Research: sources/llvm-project/flang/lib/Semantics/definable.h

## Purpose
This header declares utilities for checking whether variables, pointers, and expressions are definable in a specific semantic scope. It centralizes the public flag set and diagnostic-returning APIs used by assignment, pointer, allocation, and purity checks.

## Important APIs/data structures
`DefinabilityFlag` is an enum class wrapped by `DefinabilityFlags`. Flags describe special contexts: vector subscripts allowed, duplicate vector elements allowed, pointer definition, allocatable accepted as pointer-like, sourced allocation, pure-polymorphic exception, no definition note, event/lock/notify type allowance, potential deallocation, and warning-only impure finalization.

The public overloads of `WhyNotDefinable()` accept either a `Symbol` or an `evaluate::Expr<evaluate::SomeType>` and return `std::optional<parser::Message>`. `WhyBaseObjectIsSuspicious()` returns a constant explanatory string for objects that would be problematic in pure contexts.

## Control flow
The header does not implement control flow. It defines the contract: callers provide a source location, scope, flags, and target; a missing optional means the target is definable, while a returned message explains the restriction.

## Dependencies
The header includes enum-set utilities, evaluate expression definitions, parser source-location and message types, and `optional`. It forward declares `Symbol` and `Scope`.

## Integration points
This API is consumed by multiple semantic checkers that need consistent definability reasoning. Returning messages rather than emitting them directly allows callers to attach context-specific primary diagnostics or choose warning behavior.

## Risks
The flag set is broad and semantically dense; callers must choose flags carefully. Adding a new definability context may require both a new flag and coordinated implementation changes in `definable.cpp`.

## Test/build signals
Build coverage verifies the enum-set size and function signatures. Behavioral coverage comes from semantic tests for assignment, pointer assignment, allocation/deallocation, pure procedures, and vector-subscript restrictions.
