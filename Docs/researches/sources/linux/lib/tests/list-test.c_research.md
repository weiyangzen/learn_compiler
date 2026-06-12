# Research: sources/linux/lib/tests/list-test.c

## Purpose
This file is a KUnit coverage suite for the kernel linked-list families in `<linux/list.h>` and `<linux/klist.h>`. It validates ordinary doubly linked lists, hashed lists, and reference-counted klists through construction, mutation, traversal, and deletion scenarios.

## Important APIs/Data Structures
- `struct list_test_struct` embeds `struct list_head` for typed `list_entry()` and `list_for_each_entry()` checks.
- `struct hlist_test_struct` embeds `struct hlist_node` for hlist entry and iterator checks.
- `node_count`, `last_node`, `check_node()`, and `check_delete_node()` observe klist get/put callbacks.
- Main APIs exercised include `INIT_LIST_HEAD`, `LIST_HEAD`, `list_add*`, `list_del*`, `list_replace*`, `list_swap`, `list_move*`, `list_bulk_move_tail`, `list_cut_*`, `list_splice*`, list entry helpers, hlist add/delete/fake/move/entry helpers, and klist add/delete/remove/iterator helpers.

## Control Flow
The file defines three independent KUnit suites. The list suite walks through list-head initialization, pointer rewiring operations, predicates, splicing/cutting, typed entry lookup, and forward/reverse/safe iteration. The hlist suite mirrors this for singly headed hash lists, including `pprev` validation and safe deletion during traversal. The klist suite initializes klists with callback hooks, mutates node order, tests delayed deletion while an iterator holds a reference, and verifies immediate deletion when no reference remains.

## Dependencies
The file depends on KUnit assertions and the list/klist kernel headers. It also uses kernel allocation helpers (`kzalloc_obj`, `kmalloc_obj`, `kfree`) for initialization-path checks and assumes normal in-kernel memory allocation is available.

## Integration Points
`kunit_test_suites(&list_test_module, &hlist_test_module, &klist_test_module)` registers three suites named `list-kunit-test`, `hlist`, and `klist`. The tests integrate with the kernel list macro implementations directly; they are useful regression signals for changes to `include/linux/list.h`, `include/linux/klist.h`, or memory-model-adjacent list helpers.

## Risks
Some tests explicitly do not validate concurrency or memory-ordering guarantees, especially `list_del_init_careful()`, `list_empty_careful()`, `hlist_unhashed_lockless()`, and `klist_remove()`. Pointer-order assertions are intentionally brittle to catch semantic changes, but they can fail if helper behavior is deliberately redefined. The klist tests use global counters, so they assume normal serial KUnit execution for this suite.

## Test/Build Signals
The file builds as a GPL v2 KUnit test module/source unit. Passing signals include all three suites completing with expected pointer order, emptiness predicates, callback counts, and deletion timing. Failures usually identify a specific list primitive or iterator macro through the KUnit case name.
