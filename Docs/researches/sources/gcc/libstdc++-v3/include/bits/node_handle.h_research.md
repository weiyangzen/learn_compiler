# Research: sources/gcc/libstdc++-v3/include/bits/node_handle.h

## Purpose
This header implements libstdc++'s internal node-handle machinery for associative and unordered associative containers under the C++17 node extraction feature gate `__glibcxx_node_extract`. It provides the movable ownership objects returned by `extract` and consumed by node-based `insert`/`merge`, allowing container nodes to move between compatible containers without reallocating element storage.

## Important APIs/Data Structures
- `_Node_handle_common<_Val, _NodeAlloc>` is the ownership base for extracted nodes. It stores the node pointer, stores the allocator in a lightweight optional-union wrapper, exposes `get_allocator()`, `operator bool()`, and `empty()`, and centralizes move, reset, release, and swap logic.
- `_Optional_alloc` is a union-based internal optional allocator. It avoids a full `std::optional` dependency and enforces allocator propagation rules through `propagate_on_container_move_assignment`, `propagate_on_container_swap`, and `is_always_equal`.
- `_Node_handle<_Key, _Value, _NodeAlloc>` is the map-like specialization. It exposes `key()`, `mapped()`, and `swap()`, and caches rebounded pointers `_M_pkey` and `_M_pmapped` using `__ptr_rebind` plus `pointer_traits::pointer_to`.
- `_Node_handle<_Value, _Value, _NodeAlloc>` is the set-like specialization. It exposes `value()` and reuses the common base for allocator and node lifetime management.
- `_Node_insert_return<_Iterator, _NodeHandle>` is the return object for unique-key `insert(node_handle&&)` operations. It packages the insertion position, success flag, and any unconsumed node handle.

## Control Flow
- Construction from a container-internal node pointer activates allocator storage and records the node pointer. The map specialization additionally derives stable pointers to the key and mapped subobjects.
- Move construction and move assignment transfer both node pointer and allocator state. Assignment has three branches: adopt incoming state into an empty target, destroy the current node when replacing a non-empty target, or reset when assigned from an empty source.
- Destruction of a non-empty handle calls `_M_reset()`, which moves out the allocator, destroys the stored value through allocator traits, deallocates the node, and nulls the pointer.
- `swap()` is conditional on emptiness. Empty/non-empty pairs are normalized via `_M_move`; non-empty/non-empty pairs swap node pointers and allocator state, and the map specialization also swaps cached key/mapped pointers.
- `release()` is a non-deallocating handoff path used by friend container internals after reinsertion, so the handle relinquishes ownership without freeing the node.

## Dependencies
- `<new>` is used for placement-new construction of the allocator union member.
- `<bits/alloc_traits.h>` supplies `allocator_traits`, destruction, deallocation, and allocator propagation traits.
- `<bits/ptr_traits.h>` supplies `__ptr_rebind` and `pointer_traits::pointer_to` for allocator-aware subobject pointers.
- `<bits/version.h>` and `__glibcxx_node_extract` gate the feature to suitable language/library modes.

## Integration Points
- `_Rb_tree` and `_Hashtable` are declared as friends and are the intended producers/consumers of these types. They construct node handles from raw node pointers during extraction and call internal release paths during reinsertion/merge.
- Public container aliases such as `std::map::node_type` and `std::set::node_type` are built on top of these internal templates.
- Allocator compatibility is part of the contract: move-assignment and swap assert or propagate according to allocator traits, so container code must only transfer nodes across compatible allocator states.

## Risks
- The lifetime model is delicate. A non-empty handle owns a live node and destructor cleanup is mandatory; any missed `release()` on successful reinsertion would double-destroy the node.
- The allocator union relies on strict preconditions about which union member is active. Any misuse in future maintenance would become undefined behavior quickly.
- Map handles cache pointers into the extracted node. That is correct while the node remains owned, but future refactors must preserve the invariant that cached pointers are synchronized with node movement and swap.
- Compatibility depends on allocator trait behavior. The code asserts equality for non-propagating, non-always-equal allocators instead of trying to reconcile incompatible states.

## Test/Build Signals
- The file is compiled only when `__glibcxx_node_extract` is enabled, which effectively ties it to hosted C++17-and-later builds exposing node extraction.
- The comments and structure reference standard node-handle behavior for `map`, `set`, `unordered_map`, and `unordered_set`, so relevant validation comes from container extract/insert/merge tests and allocator-propagation regression tests.
- Presence of `_Node_insert_return` is a direct build signal that unique associative-container node insertion APIs are expected to consume this header.
