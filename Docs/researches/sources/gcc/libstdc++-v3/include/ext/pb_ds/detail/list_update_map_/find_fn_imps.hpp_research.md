# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/list_update_map_/find_fn_imps.hpp

## Purpose
- Implements search and self-adjustment for the list-update map.

## Important APIs/Data Structures
- Defines `find_imp(key_const_reference) const` plus `apply_update` overloads for metadata vs `null_type`.

## Control Flow
- The function searches linearly from the head.
- On a hit it asks `Update_Policy` whether the node should move to front; if so, it rewires the predecessor and promotes the node to `m_p_l`.

## Dependencies
- Depends on `s_eq_fn`, `s_update_policy`, optional metadata storage, and debug key-existence checks.
- Includes: none directly in this file.

## Integration Points
- Called by public `find`, by insertion duplicate checks, and indirectly by update-policy experimentation.

## Risks
- The update policy can mutate metadata on every successful lookup, so const lookup still changes internal state through `mutable` list head access.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/list_update_map_/lu_map_.hpp`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, PB_DS_V2F, PB_DS_CHECK_KEY_EXISTS, PB_DS_CHECK_KEY_DOES_NOT_EXIST.
- Source size is 93 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
