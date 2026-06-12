# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.h

## Purpose
Declares CN20K debugfs initialization/deinitialization and context-printer helpers for NPC MCAM, NIX queue contexts, and NPA aura/pool contexts.

## Important APIs/Data Structures
- `npc_cn20k_debugfs_init()` creates CN20K NPC debugfs files.
- `npc_cn20k_debugfs_deinit()` removes the NPC debugfs tree.
- `print_nix_cn20k_sq_ctx()` and `print_nix_cn20k_cq_ctx()` format CN20K NIX SQ/CQ context structures.
- `print_npa_cn20k_aura_ctx()` and `print_npa_cn20k_pool_ctx()` format CN20K NPA aura/pool context structures.

## Control Flow
The header is used by debugfs registration and generic debug dump paths. Callers pass a `seq_file` and a CN20K admin-queue response/context, and the helper emits field-by-field human-readable output.

## Dependencies
Includes Linux fs/debugfs/module/pci headers, CN20K `struct.h`, and AF `mbox.h`. It depends on CN20K context layouts such as `nix_cn20k_sq_ctx_s`, `nix_cn20k_aq_enq_rsp`, and `npa_cn20k_aq_enq_rsp`.

## Integration Points
`cn20k/debugfs.c` implements these declarations. Generic AF debugfs code can call the printers when dumping CN20K-specific context layouts that differ from older chips.

## Risks
- The include guard is named `DEBUFS_H`, which appears misspelled but still functions as a guard.
- Printer helpers must stay synchronized with CN20K structure bitfields; stale output can mislead debugging.
- Debugfs paths are optional and should not affect data-plane behavior.

## Test/Build Signals
Compile validation checks function declarations and structure visibility. Runtime signals are creation of CN20K debugfs files and readable, non-crashing context dumps.
