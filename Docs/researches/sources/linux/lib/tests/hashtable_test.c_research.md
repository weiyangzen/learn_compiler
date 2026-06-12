# Research: sources/linux/lib/tests/hashtable_test.c

## Purpose
This KUnit suite tests kernel hashtable macros and iteration patterns. It verifies initialization, empty checks, hashed-node state, add/delete behavior, full iteration, safe deletion during iteration, bucket-specific possible iteration, and safe bucket-specific deletion.

## Important APIs/data structures
The fixture type is `struct hashtable_test_entry`, containing `key`, `data`, `struct hlist_node node`, and `visited`. The suite uses `DEFINE_HASHTABLE`, `DECLARE_HASHTABLE`, `hash_init()`, `hash_empty()`, `hash_add()`, `hash_del()`, `hash_hashed()`, `hash_for_each()`, `hash_for_each_safe()`, `hash_for_each_possible()`, and `hash_for_each_possible_safe()`.

## Control flow
Each test constructs a small hashtable on the stack, inserts one or more entries, runs the relevant macro, and checks data and visit counts. The `hash_for_each_possible*` tests account for hash collisions by recording buckets for key 0 and key 1, then accepting either three visits or four visits depending on whether both keys land in the same bucket.

## Dependencies
The file includes `<kunit/test.h>` and `<linux/hashtable.h>`. It depends on hlist node semantics and hash macro expansion.

## Integration points
The suite name is `"hashtable"` and registration uses `kunit_test_suites(&hashtable_test_module)`. The Makefile builds it via `obj-$(CONFIG_HASHTABLE_KUNIT_TEST) += hashtable_test.o`.

## Risks
Because kernel hashtable iteration is bucket-based, possible-iteration tests must tolerate same-bucket keys with different key values. Stack-allocated entries must remain alive while hashed. The suite tests macro behavior with small examples, not concurrency or RCU variants.

## Test/build signals
Passing requires correct empty state, node hashed state, exact visit counts, safe deletion while iterating, and correct handling of same-bucket collisions. Build success requires `CONFIG_HASHTABLE_KUNIT_TEST`.
