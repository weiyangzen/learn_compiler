# Research: sources/llvm-project/libcxx/test/support/type_classification/semiregular.h

## Purpose
Adds default-initialization edge cases on top of copyability fixtures for semiregular concept tests.

## Important APIs/Data Structures
no_default_ctor, derived_from_non_default_initializable, has_non_default_initializable, deleted_default_ctor, derived_from_deleted_default_ctor, has_deleted_default_ctor.

## Control Flow
The file defines minimal types with missing or deleted default constructors, plus derived/member cases that propagate non-default-initializability.

## Dependencies
Depends on copyable.h, and transitively movable.h and <memory>.

## Integration Points
Used by ranges/concepts tests that need types failing default_initializable or semiregular for direct, inherited, and member reasons.

## Risks
Constructor declarations are intentionally sparse; adding defaults would invalidate concept expectations.

## Test/Build Signals
Static_assert/concept tests are the signal; there is no runtime behavior.
