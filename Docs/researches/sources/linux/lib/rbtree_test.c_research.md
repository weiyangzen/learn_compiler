# Research: sources/linux/lib/rbtree_test.c

## Purpose
This file is a kernel module selftest and microbenchmark for the generic red-black tree implementation. It validates ordinary, cached-leftmost, augmented, and postorder traversal behavior while also printing rough cycle counts for common operations.

## Important APIs/Data Structures
The test object is `struct test_node`, containing a random `key`, embedded `struct rb_node`, and augmented `val`/`augmented` fields. Global parameters include `nnodes`, `perf_loops`, `check_loops`, and `seed`. The test uses `struct rb_root_cached root`, `RB_DECLARE_CALLBACKS_MAX()` for augmentation, `struct rnd_state`, and public rbtree helpers such as `rb_insert_color()`, `rb_erase()`, `rb_first()`, `rb_next()`, and cached/augmented variants.

## Control Flow
`init()` fills test nodes with pseudo-random keys and values. Insert helpers descend the tree, link the node, and call normal, cached, augmented, or augmented-cached insertion helpers. Check functions verify inorder key ordering, red-parent rules, black-height consistency, postorder traversal counts, and augmented subtree maxima. `basic_check()` benchmarks insert/delete, cached insert/delete, inorder traversal, and first-node lookup, then repeatedly inserts and erases with validation. `augmented_check()` repeats the same pattern for augmented trees. Module init allocates nodes, seeds the RNG, runs both checks, frees nodes, and returns `-EAGAIN` to unload immediately.

## Dependencies
The file depends on module infrastructure, module parameters, rbtree augmented headers, pseudo-random helpers, slab allocation, and cycle counters from `<asm/timex.h>`.

## Integration Points
It directly validates `sources/linux/lib/rbtree.c` and the inline rbtree helpers from headers. Its module parameters let developers vary tree size, loop counts, and seed for stress or reproducibility.

## Risks
The checks use `WARN_ON_ONCE()` rather than structured test assertions, so failures are kernel-log driven. Performance numbers from `get_cycles()` are architecture and environment dependent. Duplicate keys are inserted to the right, which is intentional for this test but may differ from subsystem-specific uniqueness policies.

## Test/Build Signals
Building with the relevant rbtree test configuration should compile this module. Loading it prints benchmark lines and either warnings on invariant failures or normal completion followed by immediate unload due to `-EAGAIN`.

