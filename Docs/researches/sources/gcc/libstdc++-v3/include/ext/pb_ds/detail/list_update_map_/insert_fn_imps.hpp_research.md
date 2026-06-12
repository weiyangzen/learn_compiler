# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/list_update_map_/insert_fn_imps.hpp

## Purpose
- Implements insertion and entry allocation for the list-update map.

## Important APIs/Data Structures
- Defines `insert`, `allocate_new_entry` overloads, and `init_entry_metadata` overloads.

## Control Flow
- Insertion first calls `find_imp` to detect duplicates and to let the update policy adjust list position on an existing key.
- On a miss it allocates a new node, initializes policy metadata if needed, prepends the node to the list head, and updates debug bookkeeping.

## Dependencies
- Depends on allocator behavior, `cond_dealtor`, update-policy metadata type, and the equality/search path.
- Includes: none directly in this file.

## Integration Points
- Backs public insertion and `operator[]` for map mode.

## Risks
- Because duplicates are detected via full search, insertion cost is linear and can additionally mutate the list through the update policy.

## Test/Build Signals
- Header fragment in libstdc++ `pb_ds`; it is compiled through inclusion rather than as a standalone translation unit.
- Primary build path is inclusion from `ext/pb_ds/detail/list_update_map_/lu_map_.hpp`.
- Debug-only assertions or bookkeeping are enabled under `_GLIBCXX_DEBUG`.
- Macro conditions visible in the file include: PB_DS_CLASS_C_DEC, PB_DS_CLASS_T_DEC, PB_DS_ASSERT_VALID, PB_DS_V2F, PB_DS_CHECK_KEY_EXISTS, PB_DS_CHECK_KEY_DOES_NOT_EXIST.
- Source size is 109 lines, which is a useful signal for whether this file is a thin shard or a primary implementation header.
