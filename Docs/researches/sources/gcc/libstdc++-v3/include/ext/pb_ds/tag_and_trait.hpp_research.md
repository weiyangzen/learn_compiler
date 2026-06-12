# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/tag_and_trait.hpp

## Purpose
This header defines the PBDS type taxonomy. It introduces structural tags, invalidation-guarantee tags, `null_type` helpers, and `container_traits` specializations that describe high-level behavior for PBDS containers.

## Important APIs/data structures
- Tag hierarchy for container families: `container_tag`, `associative_tag`, `tree_tag`, `trie_tag`, `priority_queue_tag`, and concrete tags such as `rb_tree_tag`, `pat_trie_tag`, `pairing_heap_tag`, and `binary_heap_tag`.
- Invalidation markers: `basic_invalidation_guarantee`, `point_invalidation_guarantee`, and `range_invalidation_guarantee`.
- `null_type` and `null_node_update`, used as policy sentinels.
- `container_traits_base<Tag>` specializations and the wrapper `container_traits<Cntnr>`.
- Forward declaration of `detail::container_base_dispatch`, which later maps tags and policies to actual implementations.

## Control flow
There is no runtime flow. The header is entirely compile-time selection logic. Client code names a container type, `container_traits<Cntnr>` extracts `Cntnr::container_category`, and the correct `container_traits_base` specialization supplies booleans such as `order_preserving`, `erase_can_throw`, `split_join_can_throw`, and `reverse_iteration`.

## Dependencies
The only direct dependency is `ext/pb_ds/detail/type_utils.hpp` for support traits and metaprogramming utilities. Downstream PBDS headers depend on these tag names to instantiate dispatch code and to expose container properties.

## Integration points
This file sits at the center of PBDS integration. `priority_queue.hpp` consumes the heap tags, tree and trie policy headers rely on branch-structure tags, and any generic PBDS utility can query `container_traits` to reason about invalidation and operation guarantees without naming a concrete implementation.

## Risks
Behavioral flags here are declarative and easy to misuse if later implementations drift. Generic code that trusts `erase_can_throw` or `reverse_iteration` is only as correct as these specializations. Adding new tags without matching `container_traits_base` specializations would leave trait queries incomplete or ill-formed.

## Test/build signals
This header is purely template metadata, so build signals are compile-time. Useful tests are static assertions over `container_traits` for representative container tags and compile checks that sentinel types like `null_node_update` integrate cleanly with policy-based container declarations.
