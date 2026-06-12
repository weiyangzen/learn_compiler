# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/tree_policy/node_metadata_selector.hpp

## Purpose
Computes which metadata type should be stored in nodes, depending on whether a real node-update policy is active.

## Important APIs/Data Structures
Declared classes/structs:
- `for`
- `tree_metadata_helper`
- `Node_Update`
- `tree_node_metadata_dispatch`
Representative type aliases:
- `typedef typename Node_Update::metadata_type 	type`
- `typedef null_type 				type`
- `typedef dumnode_const_iterator<Key, Data, _Alloc>		__it_type`
- `typedef Node_Update<__it_type, __it_type, Cmp_Fn, _Alloc>	__node_u`
- `typedef null_node_update<__it_type, __it_type, Cmp_Fn, _Alloc> __nnode_u`
- `typedef typename tree_metadata_helper<__node_u, null_update>::type type`
Key enums/constants:
- `null_update = is_same<__node_u, __nnode_u>::value`

## Control Flow
- This header is declaration-oriented; its control flow mostly appears when templates are instantiated by owning containers.
- The file participates in `pb_ds`'s split implementation style where declarations live in a central header and behavior is partitioned into neighboring `*_fn_imps.hpp` headers.

## Dependencies
- `ext/pb_ds/detail/branch_policy/null_node_metadata.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/types_traits.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- The node-update code depends on iterator facades supplied by the concrete tree/trie container and on metadata types selected by the corresponding `node_metadata_selector` header.

## Integration Points
Integrates with tree containers that opt into node updates, especially order-statistics wrappers. The metadata selector decides whether nodes store real metadata, and the update functor is invoked from tree rotations and splice operations.

## Risks
- This header is template-heavy and largely unchecked at runtime, so most errors surface only through container misuse, debug assertions, or deep instantiation failures.

## Test/Build Signals
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
