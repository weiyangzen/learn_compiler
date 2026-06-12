# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_debugfs.c

## Purpose

`rvu_debugfs.c` creates the RVU Admin Function debugfs hierarchy when `CONFIG_DEBUG_FS` is enabled. It exposes read-mostly diagnostic files for RVU resource allocation, firmware data, CGX/RPM MAC status, NPA/NIX queue and context state, NDC cache counters, NIX traffic-manager topology, NPC MCAM and exact-match tables, CPT engine/LF state, and MCS MACsec statistics. Some nodes accept small write commands to select the LF, queue, context, or topology view to display.

The file is an operational introspection layer. It does not implement datapath behavior; it reads RVU hardware registers and in-memory driver state, formats it with `seq_file` or simple debugfs read callbacks, and creates subsystem-specific directories during AF initialization.

## Important APIs and Data Structures

- `rvu_dbg_init(struct rvu *rvu)` creates the root debugfs directory and all subsystem subtrees.
- `rvu_dbg_exit(struct rvu *rvu)` removes the root recursively.
- `RVU_DEBUG_SEQ_FOPS()` and `RVU_DEBUG_FOPS()` generate file operations for `seq_file` and simple read/write files.
- `rvu_dbg_mcs_init()` creates per-MCS `rx_stats` and `tx_stats` files for flowid, SecY, SC, SA, and port stats.
- `rvu_dbg_npa_init()` creates `npa/qsize`, `npa/aura_ctx`, `npa/pool_ctx`, and non-CN20K NDC cache files.
- `rvu_dbg_nix_init()` creates per-NIX-block `nix` or `nix1` nodes for TM tree/topology, SQ/RQ/CQ contexts, qsize, NDC cache stats, and ingress policer contexts/resources.
- `rvu_dbg_cgx_init()` creates per-CGX/RPM and per-LMAC files for link/MAC stats, DMAC filters, and firmware data.
- `rvu_dbg_npc_init()` creates NPC MCAM info/rules/RX miss stats and exact-match files when enabled.
- `rvu_dbg_cpt_init()` creates per-CPT-block files for CPT performance counters, AE/SE/IE engine status, engine info, LF info, and error info.
- Important state lives under `struct rvu`, especially `rvu->rvu_dbg`, `rvu->hw`, `rvu->fwdata`, `rvu->pf2cgxlmac_map`, `rvu->mcs_blk_cnt`, and subsystem structures such as `struct npc_mcam`, `struct nix_hw`, `struct rvu_pfvf`, `struct cpt_ctx`, and `struct mcs`.

## Control Flow

Debugfs setup begins in `rvu_dbg_init()`. The root name is selected by `rvu_get_dbg_dir_name()`: `cn20k`, `cn10k`, or `octeontx2`. The root gets common files for `rsrc_alloc`, optional `lmtst_map_table` on non-OTX2 parts, `rvu_fwdata`, and PF-to-CGX/RPM mapping when MAC blocks exist. It then calls the subsystem initializers for NPA, NIX0, NIX1, CGX/RPM, NPC, CPT0, CPT1, and MCS.

Most read callbacks use one of two patterns. For direct dump files, the callback reads hardware registers or in-memory state and prints through `seq_printf()`. For selector-based files, a write callback parses a simple command from userspace, stores the selected LF/context ID in `rvu->rvu_dbg`, and the read callback validates the selected LF before dumping the requested state.

NPA context display validates that the selected NPA LF maps to a PF_FUNC and that the aura or pool context memory is initialized. It builds an `npa_aq_enq_req`, issues `rvu_npa_aq_enq_inst()` for each selected aura/pool, and calls the appropriate context printer. NIX queue context display follows a similar model for SQ/RQ/CQ contexts through NIX admin queue reads and supports CN10K-specific context layouts.

NPC display paths lock `mcam->lock` while printing allocation state or walking installed MCAM rules. They decode match features, RX/TX actions, counters, and CN20K-specific priority/stat registers. Exact-match display paths lock `table->lock` while walking memory and CAM exact-match entries.

CPT debugfs paths use `struct cpt_ctx` to bind each file to a CPT block. They read `CPT_AF_CONSTANTS1` to determine AE/SE/IE engine ranges and then dump engine status, engine control/active registers, LF control registers, error registers, and performance counters.

## Dependencies

The file depends on debugfs, seq_file, PCI, and copy-to/from-user kernel APIs. It includes RVU register and structure headers plus subsystem headers for CGX/RPM, LMAC, NPC, NPC exact match, MCS, and CN20K debug support. Important external functions include `debugfs_create_dir()`, `debugfs_create_file()`, `debugfs_create_file_aux_num()`, `debugfs_get_aux_num()`, `rvu_read64()`, `rvu_get_blkaddr()`, `rvu_get_lf()`, `rvu_npa_aq_enq_inst()`, CGX/RPM `mac_ops`, `rvu_cgx_nix_cuml_stats()`, NPC MCAM helper APIs, exact-match helpers, and CN20K-specific debug printers.

## Integration Points

This file is called from the RVU AF driver lifecycle to create and remove the debugfs hierarchy. It integrates with nearly every AF subsystem by reading their in-memory accounting structures and AF registers: resource allocator block maps, NPA/NIX admin queues, NIX traffic-manager state, NDC caches, CGX/RPM MAC firmware data and counters, NPC MCAM/exact-match state, CPT registers, and MCS stats. The root directory and file handles are stored in `rvu->rvu_dbg`, so other code must keep the pointed-to structures valid until `rvu_dbg_exit()` removes the tree.

The command-style debugfs files are integration points for operators and tests: writing an LF or context selector changes what later reads show. These selectors are global per `rvu->rvu_dbg`, not per open file instance, so concurrent readers can observe the most recently selected target.

## Risks

- The file has many hardware-format assumptions and prints raw register fields. New silicon variants require matching context printers and register decoding, as shown by CN20K special cases.
- Selector state for qsize and context files is stored globally in `rvu->rvu_dbg`; concurrent debugfs users can race by changing the selected LF/context before another user reads.
- Several simple-read paths allocate fixed-size buffers and build tabular output. Large resource configurations can stress buffer sizing and partial-copy behavior.
- Debugfs is diagnostic and generally not ABI-stable, but write callbacks still parse userspace input and must reject malformed commands reliably.
- Some display callbacks obtain locks while reading large structures and hardware registers. Long debugfs reads can hold subsystem locks long enough to affect management operations.
- The file directly dereferences subsystem state such as `rvu->hw->table`, context pointers, firmware data, and MCS pdata. Initialization ordering and feature checks must remain consistent with the rest of the driver.
- Because debugfs files are created with modes such as `0600` or `0444`, access is limited by filesystem permissions, but exposed raw hardware state may still be sensitive on production systems.

## Test and Build Signals

Build coverage requires `CONFIG_DEBUG_FS` and the Marvell RVU AF driver configuration. Useful compile signals include valid prototypes for all generated file operations, CN20K debug helper availability, and consistent context structure layouts across silicon variants. Runtime signals include creation of the expected root directory name, successful removal by `rvu_dbg_exit()`, readable `rsrc_alloc`, `rvu_fwdata`, NPA/NIX/NPC/CPT subtrees, correct absence of optional files when a block or capability is missing, and sane error returns for invalid LF/context selector writes. Hardware validation should read representative files from each subsystem, exercise qsize and NPA/NIX context selector writes, verify NPC MCAM rule output while rules are installed, compare CGX/RPM stats against link state, and confirm CPT status files match CPT mailbox status where possible.
