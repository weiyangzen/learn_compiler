# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_keys.c

## Purpose

This file implements generic ACL flexible-key selection and encoding. It stores match element values in a common scratchpad, chooses the smallest practical set of hardware key blocks to cover requested elements, caches key-info objects by element usage, and encodes key/mask data into model-provided hardware block layouts.

## Important APIs/Data Structures

- `mlxsw_afk_element_infos[]` maps every generic `mlxsw_afk_element` to internal scratchpad geometry, type, offset, shift, and size.
- `struct mlxsw_afk` owns the key-info cache, maximum allowed blocks, backend ops, and available hardware block descriptions.
- `struct mlxsw_afk_key_info` is the selected block plan for one element usage set. It has a refcount, block count, element-to-block map, usage bitmap, and a flexible array of selected `mlxsw_afk_block` pointers.
- `struct mlxsw_afk_picker` is the temporary greedy-selection state that tracks which requested elements each block covers.
- Public functions include `mlxsw_afk_create()`, `mlxsw_afk_destroy()`, `mlxsw_afk_key_info_get()`, `mlxsw_afk_key_info_put()`, `mlxsw_afk_key_info_subset()`, block encoding/count getters, value adders, `mlxsw_afk_encode()`, and `mlxsw_afk_clear()`.

## Control Flow

- `mlxsw_afk_create()` stores backend block definitions and warns if any block instance type/size disagrees with the generic element metadata.
- Callers populate `struct mlxsw_afk_element_values` with `mlxsw_afk_values_add_u32()` and `mlxsw_afk_values_add_buf()`. Zero masks are skipped and do not mark an element as used.
- `mlxsw_afk_key_info_get()` reuses an existing key-info object when the requested usage bitmap matches exactly; otherwise it allocates a new key-info and runs the picker.
- The picker counts requested-element hits per available block, repeatedly chooses the block with the most remaining hits, subtracts covered elements from all blocks, and stops once all requested elements are covered.
- `mlxsw_afk_keys_fill()` adds high-entropy selected blocks before normal blocks, then fills `element_to_block` and selected block pointers up to `max_blocks`.
- `mlxsw_afk_encode()` iterates selected blocks, builds temporary block key/mask buffers, copies each used element from internal storage into the selected block instance geometry, applies any key diff for U32 elements, and delegates final block placement to `ops->encode_block()`.
- `mlxsw_afk_clear()` delegates a block range clear to `ops->clear_block()`.

## Dependencies

- Kernel facilities: lists, bitmaps, refcounts, allocation helpers, and errno.
- Local APIs: `item.h` low-level field get/set/copy helpers and `core_acl_flex_keys.h` public definitions.
- Backend ops supply the hardware block catalog plus `encode_block()` and `clear_block()` callbacks; this file does not know the final register/table layout.

## Integration Points

- Spectrum ACL key code defines concrete `mlxsw_afk_block` arrays that describe supported hardware key blocks and passes them into `mlxsw_afk_create()`.
- TC flower and ACL match parsers add generic values/masks to `mlxsw_afk_element_values`, request key-info for the resulting usage, then encode final keys and masks for TCAM/ATCAM programming.
- `mlxsw_afk_key_info_block_encoding_get()` and block-count getters let table programming code describe selected blocks to firmware.

## Risks

- The greedy picker optimizes by current hit count, not by exhaustive search. It is simple and deterministic, but future block catalogs could contain cases where greedy selection is not globally minimal.
- If an element cannot be covered by any available block, `mlxsw_afk_picker_most_hits_get()` eventually returns a negative error and key-info creation fails.
- `MLXSW_AFK_ELEMENT_STORAGE_SIZE` must grow whenever internal element geometry moves beyond the current scratchpad size.
- `avoid_size_check` and `u32_key_diff` are escape hatches for non-identical hardware layout; misuse can silently encode wrong keys.
- Cached key-info objects must be put by callers, otherwise `mlxsw_afk_destroy()` warns on a non-empty cache.

## Test/Build Signals

- Build signal: generated item helpers and all element enum entries compile against the internal metadata table.
- Creation signal: `WARN_ON(!mlxsw_afk_blocks_check())` during `mlxsw_afk_create()` catches backend block definitions that do not match generic element metadata.
- Encoding signal: key/mask output for U32 and buffer elements should match backend block definitions, including high-entropy block ordering.
- Lifetime signal: repeated get/put of identical element usage should reuse one key-info and leave the cache empty on destroy.
