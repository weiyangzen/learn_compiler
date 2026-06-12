# Research: sources/llvm-project/libc/test/src/__support/CPP/span_test.cpp

## Purpose
Unit tests for libc's `cpp::span`.

## Important APIs/data structures
Uses `cpp::span`, `cpp::array`, C arrays, mutable-to-const views, assignment, modification through spans, `subspan`, `first`, and `last`.

## Control flow
Tests construct spans from empty, singleton, C array, and cpp::array sources; then verify view conversion, assignment, mutation, and slicing.

## Dependencies
Depends on `CPP/span.h`, `CPP/array.h`, and unit-test assertions.

## Integration points
Protects non-owning view semantics used broadly in support code.

## Risks
Lifetime safety is not enforceable by this test and remains caller responsibility.

## Test/build signals
Passing assertions indicate pointer/size and slicing behavior match expectations.
