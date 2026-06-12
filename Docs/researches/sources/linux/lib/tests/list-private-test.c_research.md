# Research: sources/linux/lib/tests/list-private-test.c

## Purpose
This KUnit suite is a compilation and smoke test for private list primitives. It verifies that `list_private_*` helpers can operate on a structure whose `struct list_head` member is annotated as private and accessed through `ACCESS_PRIVATE()`.

## Important APIs/data structures
The local fixture is `struct list_test_struct` with `int data` and `struct list_head __private list`. The test redefines `__private` to `volatile` and redefines `ACCESS_PRIVATE()` to cast to `struct list_head *`. Target APIs include `list_private_entry()`, first/last/next/prev helpers, circular next/prev helpers, entry-is-head checks, forward/reverse/continue/from iterators, safe iterators, and `list_private_safe_reset_next()`.

## Control flow
`list_private_compile_test()` creates one entry and a list head, initializes the private list member through `ACCESS_PRIVATE()`, adds it to the list, then invokes each private-list helper or macro. Most loops have empty bodies; the point is type compatibility and macro expansion rather than runtime list algorithm coverage.

## Dependencies
The file includes `<linux/list_private.h>` and `<kunit/test.h>`. It depends on standard list primitives and private-list wrapper macros.

## Integration points
The suite name is `"list-private-kunit-test"` and registration uses `kunit_test_suite(list_private_test_module)`. The Makefile builds it via `obj-$(CONFIG_LIST_PRIVATE_KUNIT_TEST) += list-private-test.o`.

## Risks
This is mostly a compile/smoke test, so it will not catch deep runtime ordering bugs. Redefining `__private` and `ACCESS_PRIVATE` is intentionally test-local and must not leak outside this file. Empty iterator bodies mean the compiler is the primary validator.

## Test/build signals
Passing means the test compiles and runs without failing assertions or crashing. The strongest signal is build success with `CONFIG_LIST_PRIVATE_KUNIT_TEST`, proving the private-list macros accept private members through the intended access pattern.
