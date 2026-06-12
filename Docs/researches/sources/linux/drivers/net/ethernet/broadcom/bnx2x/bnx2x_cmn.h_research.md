# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_cmn.h

## Purpose

This header declares the common cross-file interfaces for the `bnx2x` driver and provides inline helpers for DMA allocation, RX producer updates, interrupt/status-block acknowledgement, ring work detection, NAPI deletion, SGE cleanup, function start, queue initialization, slow-path completion waits, and management/shared-memory flag updates. It is the contract between `bnx2x_cmn.c` and the rest of the driver.

## Important APIs/Data Structures

- Allocation macros `BNX2X_PCI_ALLOC`, `BNX2X_PCI_FALLOC`, `BNX2X_PCI_FREE`, and `BNX2X_FREE` wrap coherent DMA and heap allocation/freeing while zeroing pointers after free.
- Major declared operations include load/unload (`bnx2x_nic_load`, `bnx2x_nic_unload`), TX (`bnx2x_start_xmit`, `bnx2x_tx_int`), interrupts (`bnx2x_interrupt`, `bnx2x_msix_sp_int`, `bnx2x_int_enable`, `bnx2x_int_disable_sync`), queue setup, RSS, MAC/RX mode, CNIC, memory allocation, power, feature, MTU, and timeout handlers.
- Fast-path inlines include `bnx2x_update_rx_prod`, `bnx2x_update_fpsb_idx`, `bnx2x_ack_sb`, `bnx2x_ack_int`, `bnx2x_tx_avail`, `bnx2x_tx_queue_has_work`, `bnx2x_has_rx_work`, `bnx2x_reuse_rx_data`, and `bnx2x_tx_disable`.
- Initialization inlines include `bnx2x_func_start`, `bnx2x_set_fw_mac_addr`, `bnx2x_set_next_page_rx_bd`, `bnx2x_init_vlan_mac_fp_objs`, `bnx2x_init_bp_objs`, and `bnx2x_init_txdata`.
- Utility inlines include `bnx2x_clean_tx_queue`, `bnx2x_wait_sp_comp`, `bnx2x_extract_max_cfg`, `bnx2x_mtu_allows_gro`, `bnx2x_link_sync_notify`, and `bnx2x_update_drv_flags`.

## Control Flow

Most routines here are helper-level pieces of larger flows implemented elsewhere. During RX refill, `bnx2x_update_rx_prod()` builds a `ustorm_eth_rx_producers` structure, issues a write memory barrier, and writes producer fields to USTORM internal memory. During NAPI polling, `bnx2x_update_fpsb_idx()`, `bnx2x_has_rx_work()`, `bnx2x_has_tx_work()`, and `bnx2x_ack_sb()` determine whether work remains and whether interrupts can be re-enabled. During function start, `bnx2x_func_start()` fills ramrod parameters from multi-function mode, BD/UFP priority mapping, UDP tunnel ports, and inner RSS settings before invoking `bnx2x_func_state_change()`.

## Dependencies

- Includes Linux type, PCI, netdevice, Ethernet, and IRQ headers.
- Includes `bnx2x.h` for core state, chip macros, ring constants, register access, and shared data structures.
- Includes `bnx2x_sriov.h` for virtualization-related declarations and helpers.
- Depends on helper APIs implemented in sibling driver files, including firmware commands, function state changes, slow-path object initialization, link management, CNIC setup, DCBX, parity recovery, NVRAM, and statistics.

## Integration Points

- Serves as the public internal interface for `bnx2x_cmn.c` functions consumed by main probe/open/close code, ethtool, stats, DCB, SR-IOV, and link-management modules.
- Connects fast-path C code to hardware status blocks and interrupt controllers through `bnx2x_ack_sb()` and `bnx2x_ack_int()`.
- Connects RX ring management to firmware-visible producer memory through `bnx2x_update_rx_prod()`.
- Connects netdev feature and queue configuration callbacks to common reload, queue, and traffic-class helpers.
- Connects management firmware shared-memory updates to hardware locks via `bnx2x_update_drv_flags()` and related declarations.

## Risks

- The allocation/free macros assume a local `bp` variable. They are convenient inside driver functions but fragile if reused in a different scope.
- Inline hardware updates contain memory barriers that are part of the correctness contract. Removing or moving them can introduce rare descriptor or interrupt races.
- `bnx2x_wait_sp_comp()` polls `sp_state` under `netif_addr_lock_bh`; callers must avoid contexts where sleeping or lock ordering would be invalid.
- `bnx2x_func_start()` writes chip registers for BD mode and packages multiple feature knobs into one ramrod. Incorrect mode predicates can affect all queues on a function.
- Several helpers are chip-generation aware. Using E1x status-block or client-ID assumptions on E2/E3 paths, or vice versa, can break interrupts, statistics, or queue setup.

## Test/Build Signals

- Build signal: all declarations should match definitions across the composite `bnx2x` object, with SR-IOV and non-SR-IOV configurations both compiling.
- Fast-path signal: sustained traffic with NAPI completions should show RX producers advancing, TX completions reclaiming, and interrupts being re-enabled without stalls.
- Initialization signal: NIC load should successfully start the function, initialize BP/FP objects, configure RSS, and set up RX/TX data using these helpers.
- Negative-path signal: unload, TX drain, SGE cleanup, slow-path completion timeout, and MSI/MSI-X disable paths should not leak resources or leave queues active.
