# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/splay_tree_/traits.hpp

## Purpose
Specializes container traits so the public `pb_ds` wrappers instantiate the right node, iterator, and update types.

## Important APIs/Data Structures
Declared classes/structs:
- `Node_Update`
- `tree_traits`
- `Cmp_Fn`
- `Node_Itr`
- `Cmp_Fn_`

## Control Flow
- This header is declaration-oriented; its control flow mostly appears when templates are instantiated by owning containers.
- The file participates in `pb_ds`'s split implementation style where declarations live in a central header and behavior is partitioned into neighboring `*_fn_imps.hpp` headers.

## Dependencies
- `ext/pb_ds/detail/splay_tree_/node.hpp` is included directly and contributes either allocator traits, debug support, base-container definitions, or policy hooks.
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `bin_search_tree_` machinery, node-update policies, iterator types, and set/map wrappers selected by `tree_traits`. Public tree containers see this file only indirectly through the `splay_tree_tag` dispatch path.

## Risks
- Tree code mutates parent/child links aggressively, so iterator validity and header sentinel correctness are the main structural risk areas.

## Test/Build Signals
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
