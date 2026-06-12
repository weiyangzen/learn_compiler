# Research: sources/llvm-project/libcxxabi/test/catch_ptr.pass.cpp

## Purpose

This test checks pointer exception matching and adjusted pointer results for a hierarchy with virtual bases and mixed access. It mirrors class-reference adjustment tests but throws a pointer to a global object.

## Important APIs and Data Structures

`B`, `C1`, `C2`, and `A` form a virtual-base hierarchy where `C1` publicly virtually derives from `B`, `C2` privately virtually derives from `B`, and `A` derives from both. `global_a` is the thrown object, and each subobject has a distinct `id_`.

## Control Flow

`f1` throws `&global_a`. Nested functions catch and rethrow as `const A*`, `const B*`, `const C2*`, and `const C1*`, checking the `id_` visible through each adjusted pointer. Incorrect handlers assert false.

## Dependencies

The test depends on exceptions, pointer handler matching, virtual base adjustment metadata, and suppression of compiler warnings for intentionally shadowed catch clauses.

## Integration Points

It exercises libcxxabi pointer exception matching for derived-to-base conversions and adjusted catch object values. It complements `catch_class_04.pass.cpp` by using pointer handlers rather than reference handlers.

## Risks

Virtual base pointer adjustment must be computed correctly even though the thrown exception object is itself a pointer. Access flags and handler order can change whether `B*`, `C1*`, or `C2*` catches.

## Test and Build Signals

The file is unsupported without exceptions. Passing means each nested handler sees the expected ids `5`, `8`, `3`, and `4`, and the final catch-all in `main` absorbs the last rethrow.
