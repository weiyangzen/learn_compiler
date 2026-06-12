# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.string/format.string.std/concepts_precision.h

## Purpose
This header defines small concepts used by format parser tests to detect precision-related implementation members. It supports compile-time introspection of parser objects.

## Important APIs/data structures
The two concepts are `has_precision<T>` and `has_precision_as_arg<T>`. They use `requires(T parser)` expressions to check for `parser.__precision` and `parser.__precision_as_arg`.

## Control flow
There is no runtime flow. Concept satisfaction is computed during template constraint checking in tests that include this header.

## Dependencies
The header has only an include guard and relies on language support for concepts. It does not include standard library headers.

## Integration points
The concepts target libc++ private parser fields, so they are intended for implementation tests rather than portable user code. They help tests assert which parser types expose parsed precision values or argument-indexed precision.

## Risks
The names `__precision` and `__precision_as_arg` are internal details. Parser refactors that rename or hide these members will require changes to this helper and its consumers.

## Test/build signals
This header has no standalone signal. Consumers observe it through compile-time concept checks that either pass or reject parser types as intended.
