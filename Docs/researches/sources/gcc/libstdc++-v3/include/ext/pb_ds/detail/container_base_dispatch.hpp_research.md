# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/container_base_dispatch.hpp

## Purpose
- Maps public PBDS tags and typelist policy bundles onto concrete detail container implementations for both map and set forms.
- Acts as the compile-time switchboard that wires tags such as `list_update_tag`, `gp_hash_tag`, or `rb_tree_tag` to the corresponding implementation class.

## Important APIs/Data Structures
- Defines debug helper macros such as `PB_DS_ASSERT_VALID`, `PB_DS_CHECK_KEY_EXISTS`, and `PB_DS_CHECK_KEY_DOES_NOT_EXIST` for the included implementation headers.
- Includes each container implementation twice: once with `PB_DS_DATA_TRUE_INDICATOR` for map/value storage and once with `PB_DS_DATA_FALSE_INDICATOR` for set/null_type storage.
- Provides many `container_base_dispatch<...>::type` specializations that extract policy types with `__gnu_cxx::typelist::at_index`.

## Control Flow
- The file first establishes macro conventions for map/set variants, then bulk-includes the implementation headers under those macro settings.
- After the include phase, template specializations select the final concrete type from the user-supplied tag and policy typelist.

## Dependencies
- Depends on `ext/typelist.h` and every included PBDS detail container header listed near the top of the file.
- Debug macro behavior depends on `debug_map_base` methods exposed by the included container implementations.
- Includes: ext/typelist.h, ext/pb_ds/detail/list_update_map_/lu_map_.hpp, ext/pb_ds/detail/bin_search_tree_/bin_search_tree_.hpp, ext/pb_ds/detail/rb_tree_map_/rb_tree_.hpp, ext/pb_ds/detail/splay_tree_/splay_tree_.hpp, ext/pb_ds/detail/ov_tree_map_/ov_tree_map_.hpp, ext/pb_ds/detail/cc_hash_table_map_/cc_ht_map_.hpp, ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp, ext/pb_ds/detail/pat_trie_/pat_trie_.hpp, ext/pb_ds/detail/list_update_map_/lu_map_.hpp, ext/pb_ds/detail/bin_search_tree_/bin_search_tree_.hpp, ext/pb_ds/detail/rb_tree_map_/rb_tree_.hpp, ext/pb_ds/detail/splay_tree_/splay_tree_.hpp, ext/pb_ds/detail/ov_tree_map_/ov_tree_map_.hpp, ext/pb_ds/detail/cc_hash_table_map_/cc_ht_map_.hpp, ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp, ext/pb_ds/detail/pat_trie_/pat_trie_.hpp.

## Integration Points
- This is a high-level integration seam: public PBDS container frontends rely on these dispatch specializations to instantiate the right backend.
- The included `gp_ht_map_.hpp`, `lu_map_.hpp`, and other implementation headers expect the temporary macros defined here.

## Risks
- Macro-driven inclusion is brittle: missing an `#undef` or adding a header with incompatible macro expectations can silently alter many instantiations.
- Policy order is positional in the typelist, so an incorrect policy bundle can compile into the wrong backend or wrong comparator/hash configuration.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_ASSOC_CNTNR_BASE_DS_DISPATCHER_HPP, PB_DS_ASSERT_VALID, _GLIBCXX_DEBUG_ONLY, PB_DS_DEBUG_VERIFY, _GLIBCXX_DEBUG_VERIFY_AT, PB_DS_CHECK_KEY_EXISTS.
- Source size is 352 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
