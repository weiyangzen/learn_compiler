# Research: sources/llvm-project/libcxx/include/__utility/scope_guard.h

## Purpose
Defines a small internal RAII guard that always runs a stored callable at scope exit unless the guard object itself is not created.

## Important APIs/Data Structures
`__scope_guard<Func>` stores a callable, deletes copy/move assignment, invokes it in the destructor, and factory `__make_scope_guard` constructs the guard.

## Control Flow
Construction moves in the callable; destruction unconditionally calls it. There is no completion flag, unlike `__exception_guard`.

## Dependencies
Uses `move` and `__config`; includes undef macro support.

## Integration Points
Used for simple cleanup actions that should always happen on leaving scope.

## Risks
The callable destructor path should not throw. Because it always runs, it is not suitable for commit/rollback logic needing cancellation.

## Test/Build Signals
Runtime tests should instrument that the callable runs once on scope exit and that guard objects are non-assignable.
