# Research: sources/llvm-project/libcxx/test/support/type_classification/copyable.h

## Purpose
Defines edge-case types for testing copy constructibility and copy assignability traits/concepts.

## Important APIs/Data Structures
no_copy_constructor, no_copy_assignment, no_copy_assignment_mutable, derived_from_noncopyable, has_noncopyable, const_copy_assignment, volatile_copy_assignment, cv_copy_assignment.

## Control Flow
The file only declares or deletes special members to shape type properties; tests instantiate traits/concepts against those types to verify standard wording behavior.

## Dependencies
Depends on <memory> and movable.h for related classification fixtures.

## Integration Points
Used by type traits and concepts tests that distinguish deleted copy operations, mutable reference assignment, inherited noncopyability, member noncopyability, and cv-qualified assignment operators.

## Risks
Declaration-only special members are safe for unevaluated trait tests but can cause link errors if odr-used. Subtle overload sets can be compiler-sensitive.

## Test/Build Signals
Build signals are trait static_asserts and concept checks in downstream tests, not runtime execution.
