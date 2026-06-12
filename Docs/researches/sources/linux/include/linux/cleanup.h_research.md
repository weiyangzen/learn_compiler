# Research: sources/linux/include/linux/cleanup.h

## Purpose
Provides scope-based cleanup and guard macros using compiler cleanup attributes, enabling RAII-like pointer freeing, class construction/destruction, scoped guards, conditional guards, and lock guard declarations in C.

## Important APIs/Data Structures
- `DEFINE_FREE()` creates cleanup functions and `__free(name)` annotations for pointer/resource release.
- `no_free_ptr()`, `return_ptr()`, and `retain_and_null_ptr()` transfer ownership out of cleanup variables.
- `DEFINE_CLASS()`, `CLASS()`, `CLASS_INIT()`, and scoped-class macros build typed constructor/destructor patterns.
- `DEFINE_GUARD()`, `DEFINE_GUARD_COND()`, `guard()`, `scoped_guard()`, and `scoped_cond_guard()` automate lock-like acquisition/release.
- `DEFINE_LOCK_GUARD_*` and declaration helpers support guard classes for existing lock/unlock APIs.

## Control Flow
Variables annotated with generated cleanup attributes run destructors automatically when leaving scope. Guard macros construct temporary objects that acquire resources immediately and release at scope exit, with conditional guard variants branching to failure paths if acquisition fails.

## Dependencies
Includes compiler attributes, error helpers, and variadic macro argument utilities. Requires compiler support for `__cleanup`-style attributes used by kernel helpers.

## Integration Points
Kernel code can define resource-specific cleanup classes and lock guards to reduce repeated error-path unwinding. Lock guard variants integrate with lockdep annotations through attributes supplied in declarations.

## Risks
Automatic cleanup changes ownership semantics; forgetting `no_free_ptr()` before returning a resource causes premature release. Cleanup order follows reverse declaration order, so dependent resources must be declared carefully. Conditional guard macros can obscure control flow in complex functions.

## Test/Build Signals
Build signals include compiler attribute or macro expansion errors. Runtime/unit validation should cover normal returns, early returns, ownership transfer, conditional acquisition failure, nested guards, and lockdep correctness for generated lock classes.
