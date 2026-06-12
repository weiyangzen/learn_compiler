# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_tx.c

## Purpose
This file implements Wi-Fi 7 TX HAL helpers for programming TCL data command descriptors and configuring hardware DSCP-to-TID mapping tables. It bridges software TX metadata in `struct hal_tx_info` to little-endian hardware descriptor fields and writes TCL registers through HIF accessors.

## Important APIs/data structures
`ath12k_wifi7_hal_tx_cmd_desc_setup()` fills a `struct hal_tcl_data_cmd` from `struct hal_tx_info`, including DMA address, return buffer manager, software cookie, descriptor type, bank ID, command number, flags, data length, packet offset, TID, PMAC ID, vdev ID, AST search index, and cache set.

`ath12k_wifi7_hal_tx_set_dscp_tid_map()` programs one DSCP/TID table. The local `dscp2tid()` helper implements the default mapping by shifting DSCP right by three, yielding TID 0-7 for DSCP ranges.

## Control flow
Descriptor setup is straight-line packing: each field in `hal_tx_info` is encoded with the corresponding hardware mask and assigned to the TCL command. DSCP/TID setup first enables TCL table programming in `HAL_TCL1_RING_CMN_CTRL_REG`, computes the table address for the requested ID, packs eight 3-bit TID values into three bytes, writes the table in 32-bit chunks, then disables programming access.

## Dependencies
The file includes common and wifi7 HAL headers, `../hif.h` for `ath12k_hif_read32()` and `ath12k_hif_write32()`, and TX descriptor definitions from `hal_tx.h`/`hal_desc.h`. It depends on little-endian bitfield helpers such as `le32_encode_bits()` and register/mask definitions like `HAL_SEQ_WCSS_UMAC_TCL_REG`.

## Integration points
`hal_wcn7850_ops` exposes `ath12k_wifi7_hal_tx_set_dscp_tid_map()` and `ath12k_wifi7_hal_tx_configure_bank_register()` as HAL TX operations; the descriptor setup helper is declared for datapath TX code. The TCL descriptor generated here is consumed by hardware SW2TCL rings selected by chip-specific ring parameters in `hw.c` and `hal_wcn7850.c`.

## Risks
The DSCP/TID table writer uses byte packing and casts `u8 hw_map_val[]` to `u32 *`; that assumes enough alignment on the stack and little-endian layout compatible with the target register interface. Incorrect `bank_id`, `rbm_id`, AST hash/index, or address MSB packing will manifest as TX drops or misrouted buffer returns rather than obvious local failures.

## Test/build signals
Build should validate descriptor field names and register masks. Runtime signals include successful data TX, correct QoS/TID behavior for DSCP-marked traffic, stable buffer recycling through WBM, and absence of TCL/WBM errors during sustained TX.
