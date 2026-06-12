# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt.h

## Purpose
`bnxt.h` is the central private header for the Broadcom NetXtreme-C/E Ethernet driver. It defines hardware descriptor layouts, ring accounting helpers, feature and chip capability flags, the main `struct bnxt` device state, and exported helper prototypes used by the driver implementation files. In this subset it is the shared contract consumed by coredump, DCB, debugfs, devlink, and DIM paths.

## Important APIs/Data Structures
The header defines transmit, receive, aggregation, TPA, timestamp, notification queue, and completion descriptor structures such as `struct tx_bd`, `struct tx_bd_ext`, `struct rx_bd`, `struct tx_cmp`, `struct rx_cmp`, `struct rx_cmp_ext`, `struct rx_tpa_start_cmp`, and `struct rx_tpa_end_cmp`. Their bit masks and accessor macros are the low-level ABI between host memory and firmware/hardware completion queues.

Ring and memory management structures include `struct bnxt_ring_mem_info`, `struct bnxt_ring_struct`, `struct bnxt_db_info`, `struct bnxt_tx_ring_info`, `struct bnxt_rx_ring_info`, `struct bnxt_cp_ring_info`, and `struct bnxt_napi`. These connect DMA-backed descriptor pages, software buffer rings, doorbells, NAPI contexts, interrupt state, and DIM state.

Device-wide state lives in `struct bnxt`. It contains PCI BAR mappings, chip identity, netdev/pci pointers, ring arrays and dimensions, queue and traffic-class state, firmware capabilities, HWRM command state, link information, DCB caches, devlink handles, debugfs dentries, firmware health, context memory, crash dump state, and auxiliary device state.

Inline helpers include `bnxt_tx_avail()`, `bnxt_init_ext_bd()`, `bnxt_writeq()`, `bnxt_writeq_relaxed()`, `bnxt_db_write_relaxed()`, `bnxt_db_write()`, `bnxt_sriov_cfg()`, and `bnxt_rss_ext_op()`. The header also declares exported functions implemented elsewhere, including HWRM setup, ring reservation, link management, coredump support, coalescing updates, and reset handling.

## Control Flow
The header itself has no top-level runtime control flow, but it defines the flow contracts used by the driver. TX/RX paths build descriptors, derive ring pages and indices with macros such as `TX_RING()`, `TX_IDX()`, `RX_RING()`, `RX_IDX()`, and ring doorbell helpers, then consume completions using valid-bit macros keyed by `bp->cp_bit`.

Feature-specific flows branch through capability macros such as `BNXT_PF()`, `BNXT_VF()`, `BNXT_CHIP_P5_PLUS()`, `BNXT_SUPPORTS_TPA()`, `BNXT_SUPPORTS_MULTI_RSS_CTX()`, and `BNXT_NO_FW_ACCESS()`. These macros gate logic in coredump, DCB, devlink, and other files.

## Dependencies
The header depends on kernel networking, PCI, devlink, XDP, DIM, crash dump, rhashtable, and Broadcom auxiliary ULP interfaces. It uses hardware interface constants from `<linux/bnxt/hsi.h>` indirectly through included users and embeds many HWRM-derived constants in masks and capability checks.

## Integration Points
`struct bnxt` is the integration point for the entire driver: netdev callbacks use it through `netdev_priv()`, devlink stores it in `struct bnxt_dl`, debugfs reads its completion ring DIM fields, coredump reads firmware/version/context/crash fields, DCB reads queue and traffic-class fields, and DIM writes ring coalescing settings.

The exported prototypes at the end define cross-file boundaries. In this subset, `bnxt_get_coredump_length()`, `bnxt_get_coredump()`, `bnxt_hwrm_get_dump_len()`, `bnxt_dcb_init()`, `bnxt_dcb_free()`, `bnxt_dl_register()`, `bnxt_dl_unregister()`, and `bnxt_dim_work()` all rely on definitions in this header.

## Risks
Descriptor bit fields and endian conversions are firmware ABI sensitive. A wrong mask, shift, or little-endian conversion can corrupt packets, completions, or firmware commands.

Ring arithmetic assumes power-of-two descriptor counts and masks configured consistently with page sizing. Inconsistent `*_ring_mask`, `cp_bit`, or page count setup can cause wraparound bugs or stale completion interpretation.

The main `struct bnxt` is highly shared across asynchronous contexts: NAPI, workqueues, devlink reload, firmware reset, debugfs reads, and DCB changes all touch related state. Callers must honor locking requirements implied by fields such as `hwrm_cmd_lock`, `link_lock`, `auxdev_lock`, state bits, and netdev/rtnl locks.

## Test/Build Signals
Build coverage comes from compiling the `bnxt_en` driver with relevant options such as DCB, SR-IOV, debugfs, hwmon, flower offload, PTP, and TEE firmware crashdump support. Useful runtime signals include successful probe/open/close, packet TX/RX, RSS/TPA behavior, devlink registration, DCB netlink operations, debugfs DIM reads, firmware reset recovery, and ethtool/devlink coredump requests.
