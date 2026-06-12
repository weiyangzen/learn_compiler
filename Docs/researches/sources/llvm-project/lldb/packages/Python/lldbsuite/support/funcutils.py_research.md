# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/support/funcutils.py

## Purpose
`funcutils.py` provides a small reflection helper for deciding whether a callable should be invoked with a test-case `self` argument.

## Important APIs/Data Structures
`requires_self(func)` inspects the callable's full argument spec and bound-method attributes. It returns `False` for zero-argument callables or bound methods, and `True` for unbound callables with at least one explicit argument.

## Control Flow
The function computes argument count, checks `im_self` and `__self__`, and returns a boolean indicating whether the caller should pass `self`.

## Dependencies
It imports Python's `inspect` module.

## Integration Points
`lldbsuite.test.decorators.skipTestIfFn` uses this helper to support skip predicates that either accept the active test instance or take no arguments.

## Risks
The heuristic is simple and may not fully model callables using `*args`, keyword-only parameters, descriptors, or custom `__call__` objects. Incorrect classification can raise `TypeError` during decorator evaluation.

## Test/Build Signals
Decorator behavior is the signal: skip predicates should be called with the expected arity. Failures appear as `TypeError` from wrapper invocation before a test body runs.
