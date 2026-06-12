# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/standard_policies.hpp

## Purpose
Collects default policy selections so higher-level containers can infer hashes, equality, probes, resize policies, and trie access traits.

## Important APIs/Data Structures
Declared classes/structs:
- `default_hash_fn`
- `default_eq_fn`
- `default_comb_hash_fn`
- `default_resize_policy`
- `default_update_policy`
- `default_probe_fn`
Representative type aliases:
- `typedef std::tr1::hash<Key> 				type`
- `typedef std::equal_to<Key> 				type`
- `typedef direct_mask_range_hashing<> 			type`
- `typedef typename Comb_Hash_Fn::size_type 			size_type`
- `typedef direct_mask_range_hashing<size_type> 		default_fn`
- `typedef is_same<default_fn, Comb_Hash_Fn> 		same_type`
- `typedef hash_exponential_size_policy<size_type> 		iftrue`
- `typedef hash_prime_size_policy 				iffalse`
Key enums/constants:
- `default_store_hash = false`

## Control Flow
- This header is declaration-oriented; its control flow mostly appears when templates are instantiated by owning containers.
- The file participates in `pb_ds`'s split implementation style where declarations live in a central header and behavior is partitioned into neighboring `*_fn_imps.hpp` headers.

## Dependencies
- `memory` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/hash_policy.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/list_update_policy.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/detail/branch_policy/null_node_metadata.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/tree_policy.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/trie_policy.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `ext/pb_ds/tag_and_trait.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- `tr1/functional` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.

## Integration Points
Acts as a bridge from user-visible defaults to low-level detail policies. Hash tables, list-update maps, and tries can instantiate with minimal explicit template arguments because this header chooses compatible defaults.

## Risks
- This header is template-heavy and largely unchecked at runtime, so most errors surface only through container misuse, debug assertions, or deep instantiation failures.

## Test/Build Signals
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
