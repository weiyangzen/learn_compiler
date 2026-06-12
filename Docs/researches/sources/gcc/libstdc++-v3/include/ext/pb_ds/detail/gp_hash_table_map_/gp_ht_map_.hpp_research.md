# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp

## Purpose
- Defines the core general-probing hash table backend for PBDS map/set containers.
- Assembles hash, equality, probing, resizing, iterator, and optional debug layers into one template class.

## Important APIs/Data Structures
- `PB_DS_GP_HASH_NAME<Key, Mapped, Hash_Fn, Eq_Fn, _Alloc, Store_Hash, Comb_Probe_Fn, Probe_Fn, Resize_Policy>` is the main class template.
- Key data structures are `entry_status`, `entry`, the rebound `entry_array`, and unordered point/forward iterators included from `unordered_iterator/*`.
- Public API includes constructors, `insert`, `operator[]`, `find`, `erase`, `erase_if`, `clear`, iterators, policy accessors, and optional `trace()`/`assert_valid()`.

## Control Flow
- The class inherits `hash_eq_fn`, `Resize_Policy`, `ranged_probe_fn`, and `types_traits`, so most operations are layered combinations of those policies.
- Insertion and lookup route through `find_ins_pos`, `insert_imp`, and `find_key_pointer`; resize policy callbacks gate `do_resize_if_needed` and `resize_imp`.
- Implementation is split into multiple included `*_imps.hpp` shards at the end of the header.

## Dependencies
- Depends on `ranged_probe_fn.hpp`, `hash_eq_fn.hpp`, `types_traits.hpp`, `exception.hpp`, the unordered iterator headers, and an external resize policy contract.
- Debug behavior depends on `debug_map_base.hpp` under `_GLIBCXX_DEBUG`.
- Includes: ext/pb_ds/tag_and_trait.hpp, ext/pb_ds/detail/hash_fn/ranged_probe_fn.hpp, ext/pb_ds/detail/types_traits.hpp, ext/pb_ds/exception.hpp, ext/pb_ds/detail/eq_fn/hash_eq_fn.hpp, utility, iostream, ext/pb_ds/detail/debug_map_base.hpp, debug/debug.h, ext/pb_ds/detail/unordered_iterator/point_const_iterator.hpp, ext/pb_ds/detail/unordered_iterator/point_iterator.hpp, ext/pb_ds/detail/unordered_iterator/const_iterator.hpp, ext/pb_ds/detail/unordered_iterator/iterator.hpp, ext/pb_ds/detail/gp_hash_table_map_/constructor_destructor_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/find_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/resize_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/debug_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/info_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/policy_access_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/erase_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/iterator_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/insert_fn_imps.hpp, ext/pb_ds/detail/gp_hash_table_map_/trace_fn_imps.hpp.

## Integration Points
- Included by `container_base_dispatch.hpp` under both map and set macro configurations.
- Policy accessors expose the embedded hash/equality/probe/resize subobjects to higher layers and user code.

## Risks
- Correctness depends on tight coordination between probe policy, resize policy, cached-hash mode, and `m_num_used_e` bookkeeping.
- The heavy macro/template split makes partial edits easy to break without immediate localized compiler errors.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/gp_hash_table_map_/gp_ht_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Optional tracing is compiled only when the matching `PB_DS_*_TRACE_` macro is defined.
- Macro conditions visible in the file include: PB_DS_HT_MAP_TRACE_, _GLIBCXX_DEBUG, PB_DS_DATA_TRUE_INDICATOR, PB_DS_GP_HASH_NAME, PB_DS_DATA_FALSE_INDICATOR, PB_DS_CLASS_T_DEC.
- Source size is 714 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
