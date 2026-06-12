# Research: sources/gcc/libstdc++-v3/include/backward/hashtable.h

## Purpose
`backward/hashtable.h` implements the legacy SGI-style `__gnu_cxx::hashtable` used by deprecated hash-based extension containers. It provides node storage, bucket management, iterators, insertion/lookup/erasure primitives, resizing by prime bucket counts, and allocator-aware ownership logic for the old hash container family.

## Important APIs and data structures
- Node type: `_Hashtable_node<_Val>` with `_M_next` and stored value `_M_val`.
- Container template: `hashtable<_Val, _Key, _HashFcn, _ExtractKey, _EqualKey, _Alloc>`.
- Iterator types: `_Hashtable_iterator` and `_Hashtable_const_iterator`, both forward iterators carrying the current node and owning table pointer.
- Bucket storage: `_Vector_type`, a `std::vector<_Node*, _Nodeptr_Alloc>`.
- Hash-policy helpers: `_Hashtable_prime_list`, `__stl_next_prime`, `_M_bkt_num_key`, `_M_bkt_num`.
- Core operations: `insert_unique`, `insert_equal`, `find_or_insert`, `find`, `count`, `equal_range`, `erase`, `resize`, `clear`, `_M_copy_from`.

## Control flow
Construction initializes the bucket vector to the next prime size at or above the requested count. Iteration walks linked nodes within a bucket and then scans forward through the bucket vector to find the next non-empty chain. Lookup operations compute a bucket index via `_M_hash(key) % bucket_count` and linearly traverse the selected chain using `_M_equals` and `_M_get_key`.

Insertion has two paths. `insert_unique` resizes first, then rejects duplicates within the destination bucket before pushing a new node at the head. `insert_equal` also resizes first, but if an equivalent key is found it inserts immediately after that node so equivalent keys remain clustered; otherwise it prepends. `find_or_insert` follows the unique-key logic but returns a mutable reference to the existing or newly inserted value.

Erasure is more intricate. Key-based erase traverses a bucket chain while guarding against aliasing between the erase key reference and a node’s stored key; it may defer deletion of one node via `__saved_slot` to avoid invalidating the key reference too early. Range erase delegates to `_M_erase_bucket` helpers, which delete linked-list segments across one or more buckets. `clear()` walks every bucket and deletes all nodes.

Resizing is triggered when the element-count hint exceeds the current bucket count. The new bucket array uses the next prime size, then rethreads existing nodes into new buckets without reallocating the nodes themselves. Copying allocates a fresh bucket vector and clones each linked list node-by-node, with exception cleanup via `clear()` if cloning fails.

## Dependencies
- Standard headers: `<vector>`, `<iterator>`, `<algorithm>`.
- Internal libstdc++ headers: `<bits/stl_function.h>`, `<ext/alloc_traits.h>`, `<backward/hash_fun.h>`.
- Relies on allocator rebinding through `__gnu_cxx::__alloc_traits`.
- Serves deprecated GNU extension containers such as `hash_set`, `hash_map`, `hash_multiset`, and `hash_multimap`.

## Integration points
- Acts as the implementation substrate behind the old SGI/GNU hash container wrappers in the backward compatibility layer.
- Depends on an external `_ExtractKey` functor, so container adapters can store either values or key-value pairs while deriving lookup keys uniformly.
- Uses the separate `hash_fun.h` policy layer for default hashing and the build/install logic from `include/Makefile.am` to remain available in hosted backward builds.

## Risks
- Collision handling is simple chained hashing with linear scans per bucket, so performance degrades sharply with poor hash distributions.
- Iterator validity and erase behavior are subtle because nodes are singly linked and bucket-local, especially in the presence of equivalent keys.
- Prime-based resizing and old allocator machinery reflect historical design constraints and do not match modern unordered-container semantics or ABI.
- The key-alias protection in `erase(const key_type&)` is a sign of fragile semantics around references into container storage.

## Test/build signals
- The file defines complete container mechanics, so compile and runtime tests of `hash_map`/`hash_set` behavior directly exercise it.
- Exception-safety code in `_M_new_node`, `resize`, and `_M_copy_from` indicates tests likely cover allocation failure or strong/basic guarantee behavior.
- Explicit comments naming the four hash container wrappers signal the expected downstream integration surface for backward-compatibility tests.
