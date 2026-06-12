# Research: sources/linux/tools/testing/selftests/kvm/include/sparsebit.h

## Purpose
Declares a sparse bitset library for representing large guest physical/virtual page sets efficiently.

## Important APIs/data structures
Opaque `struct sparsebit`, index/count typedefs, allocation/copy/free functions, range and single-bit query APIs, set/clear APIs, dump/validate helpers, and `sparsebit_for_each_set_range()`.

## Control flow
Callers allocate a sparsebit, mutate set or clear ranges, query first/next ranges, and free through pointer-to-pointer cleanup.

## Dependencies
Includes boolean, integer, and stdio headers; uses `u64` from the surrounding KVM type environment.

## Integration points
`kvm_util.h` uses sparsebits to track unused physical pages, protected pages, valid virtual pages, and mapped virtual pages.

## Risks
Iteration macro requires at least one set bit; calling it on an all-clear set can abort through `sparsebit_first_set()`. The opaque implementation must preserve compression invariants.

## Test/build signals
Memory allocator and VM mapping tests exercise sparsebit allocation and range tracking.
