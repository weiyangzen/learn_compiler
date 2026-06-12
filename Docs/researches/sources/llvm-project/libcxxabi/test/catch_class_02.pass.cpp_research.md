# Research: sources/llvm-project/libcxxabi/test/catch_class_02.pass.cpp

## Purpose

This test extends class exception matching to simple public inheritance. It verifies that an `A` exception can be caught first as `A` and, after rethrow, as its public base `B`.

## Important APIs and Data Structures

`struct B` and derived `struct A` both carry static live-object counts and `id_` fields. `A` constructs its `B` base with `id - 1`, allowing the final base catch to prove that the pointer/reference was adjusted to the base subobject.

## Control Flow

`f1` creates and throws an `A(3)`. `f2` catches by value as `A`, validates live counts and `A::id_`, then rethrows. `main` catches as `const B&` and checks that `B::id_ == 2` before final count cleanup.

## Dependencies

The test requires exception support, public base-class handler matching, catch-by-value construction, and destructor cleanup. It includes `<exception>`, `<stdlib.h>`, and `<assert.h>`.

## Integration Points

It exercises libcxxabi's `can_catch` logic for derived-to-base matching and adjusted handler addresses, plus rethrow preservation of the original dynamic exception object.

## Risks

Incorrect base adjustment would expose the wrong `id_`. Overly broad or ordered matching errors could let the `B` handler inside `f2` catch before the intended `A` handler.

## Test and Build Signals

The lit file is unsupported under `no-exceptions`. Success is clean completion with nonzero live counts during handling and both `A::count` and `B::count` returning to zero.
