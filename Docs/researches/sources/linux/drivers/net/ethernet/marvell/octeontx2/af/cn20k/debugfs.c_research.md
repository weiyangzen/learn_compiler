# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.c

## Purpose
Implements CN20K debugfs views for NPC MCAM allocation state and printers for CN20K NIX/NPA hardware context dumps.

## Important APIs/Data Structures
- Debugfs show handlers: `npc_mcam_layout_show()`, `npc_mcam_default_show()`, `npc_vidx2idx_map_show()`, `npc_idx2vidx_map_show()`, and `npc_defrag_show()`.
- Public lifecycle functions: `npc_cn20k_debugfs_init()` and `npc_cn20k_debugfs_deinit()`.
- Public printers: `print_nix_cn20k_sq_ctx()`, `print_nix_cn20k_cq_ctx()`, `print_npa_cn20k_aura_ctx()`, and `print_npa_cn20k_pool_ctx()`.
- Uses `struct npc_priv_t`, `struct npc_subbank`, xarrays for PF/index/virtual-index maps, defrag list nodes, and CN20K NIX/NPA context structures.

## Control Flow
Initialization creates read-only debugfs files under `rvu->rvu_dbg.npc`. Each show handler reads the current NPC private state, locks subbanks or global defrag state where needed, and emits tabular allocation or mapping data. Deinit removes the NPC debugfs tree recursively.

The context printer helpers do not fetch hardware themselves; they receive already-populated admin queue responses and print each relevant bitfield through `seq_printf()`.

## Dependencies
Uses Linux debugfs, seq_file, xarray, bitmap, mutex, and PCI/module headers. Depends on CN20K `struct.h`, generic RVU headers, `debugfs.h`, and `cn20k/npc.h` for default-rule lookup.

## Integration Points
This file integrates with the AF debugfs hierarchy and CN20K NPC allocation subsystem. It exposes MCAM subbank occupancy, default rule indices, virtual-index mappings, and defragmentation movement history for operational debugging.

## Risks
- Debug output traverses live xarrays and bitmaps; missing locks around some xarray reads could show transient state.
- `npc_cn20k_debugfs_deinit()` removes `rvu->rvu_dbg.npc` recursively, so callers must ensure ownership of that directory is CN20K NPC debugfs.
- Printers assume context structures match hardware layout exactly.

## Test/Build Signals
Build signals include successful AF debugfs compilation with CN20K structures. Runtime signals are readable debugfs files, stable output during MCAM allocation/free/defrag activity, and accurate SQ/CQ/aura/pool context dumps.
