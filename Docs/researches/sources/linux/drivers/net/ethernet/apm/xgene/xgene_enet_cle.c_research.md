# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_cle.c

## Purpose
- This file programs the X-Gene classifier/preclassifier engine and RSS setup used primarily by XGMII/XGENET paths.
- It translates software classifier tree, database pointer, sideband, secret key, and indirection-table structures into hardware RAM writes.

## Important APIs/Data Structures
- Conversion helpers include `xgene_cle_sband_to_hw()`, `xgene_cle_idt_to_hw()`, `xgene_cle_dbptr_to_hw()`, `xgene_cle_kn_to_hw()`, and `xgene_cle_dn_to_hw()`.
- Hardware programming helpers include `xgene_cle_poll_cmd_done()`, `xgene_cle_dram_wr()`, `xgene_cle_enable_ptree()`, `xgene_cle_setup_dbptr()`, `xgene_cle_setup_node()`, and `xgene_cle_setup_ptree()`.
- RSS/classifier orchestration is in `xgene_cle_setup_rss()` and `xgene_enet_cle_init()`, exported through `const struct xgene_cle_ops xgene_cle3in_ops`.

## Control Flow
- XGMII hardware initialization in `xgene_enet_main.c` fills classifier limits and calls `pdata->cle_ops->cle_init()`.
- Initialization sets up default DB pointers, writes the packet tree nodes, configures RSS sideband and secret keys, writes the RSS indirection table, and enables the parser tree.
- Each DRAM write waits for the classifier command-done bit with a timeout before advancing.

## Dependencies
- Depends on `xgene_enet_main.h` and classifier structures/constants from `xgene_enet_cle.h`.
- Uses Linux MMIO, random key generation, delay/polling helpers, and ring destination/buffer-pool values from private driver state.

## Integration Points
- Provides the classifier ops table selected by `xgene_enet_setup_ops()` for XGMII/default hardware.
- Its RSS indirection entries point traffic at RX destination rings and buffer pools created by `xgene_enet_main.c`.
- Works alongside XGMAC CLE bypass paths, which are used when full classifier setup is not selected.

## Risks
- Classifier tree encoding is dense and hardware-specific; wrong bit packing can silently misroute or drop packets.
- Timeouts in command polling abort initialization and prevent probe from completing for XGMII modes.
- RSS setup depends on ring counts and buffer pool IDs being valid before classifier programming starts.

## Test/Build Signals
- Build signal is `xgene_cle3in_ops` resolving the `cle_ops` reference used by main initialization.
- Runtime signals are successful XGMII probe, RSS distribution across configured RX rings, and absence of classifier command timeout errors.
