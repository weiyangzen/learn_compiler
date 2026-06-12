# Research: sources/gcc/libiberty/testsuite/test-doubly-linked-list.c

## Purpose
Exercises the macro-generated doubly linked list operations shipped elsewhere in libiberty, validating both forward/backward linkage and wrapper metadata updates.

## Important APIs/Data Structures
Important local types are `ListNodeType`, `LinkedListWrapperType`, and `struct test_data_t`. The test instantiates macro families from `doubly-linked-list.h`, including append/prepend/insert/remove/swap/pop operations and merge-sort helpers. Support routines include `l_new_node`, `compare_nodes`, `find_last_node`, `run_test`, and `check`.

## Control Flow
`main` starts from an empty wrapper, appends six nodes, sorts them, records a node for later removal, then performs a sequence of mutations: prepend, insert-before, remove, swap first/last, swap adjacent nodes, swap non-adjacent nodes, sort again, pop front, pop back, and swap whole lists with a second wrapper. After each mutation, `check` validates the list both forward and backward against the corresponding expected content array and verifies that `first`, `last`, and `size` remain coherent.

## Dependencies
Includes `stdbool.h`, `stdlib.h`, `stdio.h`, and `doubly-linked-list.h`. The generated operations come entirely from the header macros.

## Integration Points
This is the regression harness for the doubly linked list macro API. Because the list logic is macro-generated, a dedicated concrete instantiation like this is important to catch linkage and metadata regressions.

## Risks
`l_new_node` does not check `malloc` failure, which is acceptable for a small test binary but means OOM crashes rather than reported failures. Coverage is strong for pointer rewiring but limited to integer payloads and one wrapper shape.

## Test/Build Signals
`testsuite/Makefile.in` builds and runs `test-doubly-linked-list` as part of `really-check`. The program prints `PASS`/`FAIL` markers for each operation and exits with `EXIT_FAILURE` on any regression.
