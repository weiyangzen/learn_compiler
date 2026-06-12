# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.c

## Purpose
This file implements CN20K-specific NPC support for the Marvell RVU Admin Function driver. It programs parser/KPU/KPM profiles, programs and reads CN20K extended MCAM entries, allocates/free MCAM indexes by subbank and key width, maintains optional virtual-index mappings for defragmentable rules, performs MCAM defragmentation, and allocates/free default steering rules for CGX/LBK functions.

## Important APIs and Data Structures
- `npc_cn20k_init()` / `npc_cn20k_deinit()` initialize and release global CN20K NPC private state.
- `npc_cn20k_parser_profile_init()`, `npc_cn20k_load_mkex_profile()`, and `npc_cn20k_apply_custom_kpu()` load built-in or firmware-supplied parser and MKEX profiles into NPC registers.
- `npc_cn20k_config_mcam_entry()`, `npc_cn20k_read_mcam_entry()`, `npc_cn20k_clear_mcam_entry()`, `npc_cn20k_enable_mcam_entry()`, and `npc_cn20k_copy_mcam_entry()` are the low-level MCAM register operations.
- `npc_cn20k_ref_idx_alloc()` and `npc_cn20k_idx_free()` are the CN20K allocation/free entry points used by mailbox-level MCAM allocation paths.
- `npc_cn20k_defrag()` compacts virtual-index backed MCAM entries across subbanks and records moves in `npc_priv.defrag_lh`.
- `npc_priv` is the central singleton `struct npc_priv_t`, holding subbank geometry, `xarray` maps, default-rule maps, virtual-index maps, and defrag state.
- `struct npc_subbank` tracks per-subbank bank ranges, free/used flags, key type, bitmaps for bank0/bank1 slots, free count, and a mutex.
- `struct npc_defrag_node` is local to this file and models subbank state during a defrag pass.

## Control Flow
Initialization starts in `npc_cn20k_init()`, which calls `npc_priv_init()` to read NPC constants, derive subbank geometry, allocate `npc_priv.sb`, initialize xarrays, build a search order, populate restricted first/last subbank indexes, and map all enabled PF/VF `pcifunc` values into dense per-function slots. It then writes all MCAM sections to X2 mode through `npc_setup_mcam_section()` and marks `npc_priv.init_done`.

Parser profile initialization disables KPM entries and KPUs, loads the base KPU profile, writes second-pass mapping, configures PKIND actions, writes KPM CAM/action entries through `npc_config_kpmcam()` and `npc_config_kpmaction()`, enables the valid KPM entries, and enables associated KPUs. MKEX profile loading chooses the default profile, a profile embedded in custom KPU firmware, or a firmware database profile by name, then writes KEX config, extractor LID, extractor LTYPE, and hash profile registers.

MCAM write paths validate the caller and interface in mailbox handlers, translate virtual indexes to physical indexes, lock `mcam->lock`, disable the target entry, clear stale CAM/register state, write CAM0/CAM1 match words, action/vtag/action2 registers, hardware priority, and then re-enable if requested. X2 entries program one hardware bank, while X4 entries span both banks. Read and copy paths reverse or duplicate that register layout and require matching source/destination key types.

Allocation first classifies requests as reference-based or no-reference, contiguous or non-contiguous, X2 or X4, virtual-index eligible or not. It searches suitable used subbanks, free subbanks, and finally restricted subbanks, using bitmaps to reserve slots and xarrays to map MCAM indexes to owning `pcifunc`. Virtual, non-contiguous, no-reference allocations allocate a high virtual index and keep `vidx -> physical` and `physical -> vidx` maps.

Defragmentation locks `mcam->lock` and all subbanks, builds candidate lists by key type, excludes restricted or empty subbanks, detects subbanks with reference allocations, then repeatedly moves entries from a subbank with few virtual entries into a subbank with many free slots. Each move updates virtual-index maps, disables/copies/enables hardware MCAM state, preserves stats, updates PF maps and MCAM software maps, and records the old/new mapping.

Default-rule allocation allocates X2 rules at low hardware priority for CGX/LBK functions, stores rule indexes in `xa_pf2dfl_rmap`, and handles PF, VF, and LBK differently. Freeing removes map entries, disables MCAM rules, frees indexes, and removes matching `mcam_rules` list nodes.

## Dependencies
This file depends on RVU core helpers and state from `rvu.h`, NPC common helpers from `npc.h`, `rvu_npc.h`, `rvu_npc_fs.h`, hash support from `rvu_npc_hash.h`, KPU profile definitions from `npc_profile.h`, and CN20K register/header definitions from `cn20k/npc.h` and `cn20k/reg.h`. It uses Linux `xarray`, bitmaps, mutexes, lists, endian helpers, and MMIO via `rvu_read64()`/`rvu_write64()`.

## Integration Points
The mailbox layer invokes handlers such as `rvu_mbox_handler_npc_cn20k_mcam_write_entry()`, `rvu_mbox_handler_npc_cn20k_mcam_read_entry()`, `rvu_mbox_handler_npc_cn20k_mcam_alloc_and_write_entry()`, `rvu_mbox_handler_npc_cn20k_get_kex_cfg()`, `rvu_mbox_handler_npc_defrag()`, and default-rule query handlers. Non-CN20K NPC allocation code can call the CN20K allocation/free wrappers when the platform uses CN20K MCAM subbanks. Flow-install helpers integrate through `npc_update_flow()` and MCAM software maps in `struct npc_mcam`.

## Risks
- `npc_priv` is global singleton state, so multiple devices or reinit paths would need strict assumptions about one active CN20K NPC instance.
- Defrag intentionally avoids rollback on several failures because inconsistent maps imply allocator bugs; partial move failures can leave difficult-to-recover state.
- X2/X4 key type handling is subtle: a wrong key-type map or request key type can program the wrong bank width or silently ignore key-type bits.
- Virtual indexes occupy a range above physical MCAM indexes; callers must consistently translate through `npc_cn20k_vidx2idx()` and `npc_cn20k_idx2vidx()`.
- Several rollback paths log errors but cannot fully restore all xarray and bitmap state if intermediate operations fail.
- Default-rule priority and restricted-subbank heuristics are policy-heavy and can starve or fragment allocations under unusual rule patterns.

## Test/Build Signals
Build signals are mostly compile-time integration with the Linux driver tree: correct availability of included RVU/NPC headers, register macros, and mailbox structs. Runtime validation depends on CN20K hardware or emulation: parser profile programming, MCAM read-after-write, X2/X4 allocation/free accounting, default-rule installation for PF/VF/LBK, and `NPC_MCAM_DEFRAG` behavior. Useful focused tests would exercise contiguous/non-contiguous allocation, virtual index translation, defrag after many virtual entries, and mailbox read/write handlers for both RX and TX interfaces.
