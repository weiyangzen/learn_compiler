# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.h

## Purpose

`rvu_npc.h` is a narrow internal header for shared NPC core helpers implemented in `rvu_npc.c`. It exposes KPU profile programming, firmware database profile mapping, enable-mask generation, and MCAM bitmap operations to adjacent AF source files.

## Important APIs and Data Structures

- `npc_enable_mask(int count)` returns the disable-mask pattern used while enabling only a fixed count of KPU entries.
- `npc_load_kpu_profile(struct rvu *rvu)` loads or falls back to the active NPC KPU profile.
- `npc_config_kpuaction()` writes KPU or PKIND action registers from `struct npc_kpu_profile_action`.
- `npc_fwdb_prfl_img_map()` maps firmware-database profile images and returns the mapped address and size.
- `npc_mcam_clear_bit()` and `npc_mcam_set_bit()` update the MCAM allocation bitmaps and free count.

The header does not define new structs; it references `struct rvu`, `struct npc_mcam`, and `struct npc_kpu_profile_action` from the broader AF/NPC header set.

## Control Flow

This header does not contain executable control flow. It defines the contract for helpers that are used during NPC initialization, parser profile loading, and MCAM resource reservation/freeing. Callers include NPC core code and exact-match setup that needs to reserve MCAM drop-rule slots.

## Dependencies

The header assumes prior visibility of RVU/NPC types from surrounding include order. It is protected by `RVU_NPC_H` and is meant for the AF driver internals, not for generic networking code.

## Integration Points

- `rvu_npc.c` provides all declared functions.
- Exact-match and CN20K-related code can use the MCAM bitmap functions and profile helpers without reaching into private static functions.
- Firmware database profile loading code shares `npc_fwdb_prfl_img_map()` with KPU and MKEX profile selection.

## Risks

- `npc_mcam_set_bit()` and `npc_mcam_clear_bit()` have lock expectations in their implementation. The header does not encode that requirement, so callers must know to hold `mcam->lock` unless they are in initialization before concurrency.
- The header exposes low-level resource mutation rather than a full allocator API. Misuse can desynchronize the forward/reverse bitmaps and free count.
- It relies on include-order type availability; moving it into a more standalone compilation context may require forward declarations or additional includes.

## Test and Build Signals

- Build signals are mostly missing-prototype or include-order failures when new users include this header without the core RVU/NPC types.
- Runtime signals come from MCAM reservation users: a bad bitmap update can show up as duplicate MCAM allocation, incorrect free counts, or failure to install exact-match drop rules.
