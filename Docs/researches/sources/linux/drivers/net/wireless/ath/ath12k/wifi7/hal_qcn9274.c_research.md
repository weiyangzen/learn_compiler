# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.c

## Purpose

`hal_qcn9274.c` implements the QCN9274-family Wi-Fi 7 HAL binding, including QCN9274 v1/v2 and IPQ5332/IPQ5424 register tables, SRNG configuration templates, compact RX descriptor accessors, chip HAL parameters, TCL-to-WBM RBM mapping, and the `hal_qcn9274_ops` operation table.

## Important APIs/Data Structures

- `hw_srng_config_template[]` defines ring IDs, ring counts, entry sizes, directions, MAC types, and maximum sizes for REO, TCL, CE, WBM, RXDMA, PPE, and monitor ring types.
- Register tables `qcn9274_v1_regs`, `qcn9274_v2_regs`, `ipq5332_regs`, and `ipq5424_regs` provide chip-specific offsets for TCL, WBM, REO, CE, PCIe, PPE, reset, and QRTR registers.
- QCN9274 compact RX descriptor helpers extract L3 padding, encryption type, decap type, mesh control, sequence state, MSDU length, rate metadata, TID, peer ID, address-2, multicast/broadcast, checksum/decrypt state, source link ID, MPDU error bitmap, crypto header, 802.11 header, payload pointer, and descriptor offsets.
- `ath12k_hw_hal_params_qcn9274` and `ath12k_hw_hal_params_ipq5332` set RX buffer RBM and WBM2SW cookie-conversion enable masks.
- `ath12k_hal_srng_create_config_qcn9274()` clones the SRNG template and fills register start/stride fields using the active `hal->regs`.
- `ath12k_hal_tcl_to_wbm_rbm_map_qcn9274[]` maps TCL rings to WBM release rings and RBM IDs.
- `hal_qcn9274_ops` exports QCN9274 descriptor accessors plus common Wi-Fi 7 SRNG, CE, REO, WBM, RX, and cookie-conversion helpers.

## Control Flow

When the common HAL selects this family, `ath12k_wifi7_hal_init()` installs one of the register tables and `hal_qcn9274_ops`. SRNG configuration then `kmemdup()`s `hw_srng_config_template` and computes register bases and strides for each host-visible ring type from the selected register table. RX processing calls into QCN9274 compact descriptor accessors to normalize descriptor fields into `struct hal_rx_desc_data`. REO command initialization and status decoding use TLV64 helpers, and QCN9274 additionally exposes `reo_shared_qaddr_cache_clear` for clearing the shared queue-address cache.

## Dependencies

The file includes `hal_desc.h`, `hal_qcn9274.h`, `hw.h`, Wi-Fi 7 `hal.h`, and `hal_tx.h`. It depends on descriptor masks and compact descriptor structures, common HAL helpers in `hal.c`, common RX/REO helpers in `hal_rx.c`, and generic ath12k memory allocation and endian/bitfield utilities.

## Integration Points

`hal.c` maps QCN9274 v1, QCN9274 v2, IPQ5332, and IPQ5424 hardware revisions to this operation table and the appropriate register/parameter tables. Data path code reaches this file through `ab->hal.ops` for RX descriptor extraction, SRNG creation, CE descriptor setup, REO command/status TLV handling, queue-address cache clearing, and WBM/TCL RBM mapping.

## Risks

- The SRNG template includes some host-inaccessible LMAC ring placeholders and zero-entry rings; callers must respect `max_rings` and ring direction.
- Register stride calculations assume adjacent ring offsets are correctly represented in each chip table; a single wrong table value affects all rings of that type.
- IPQ5332/IPQ5424 CE register bases are expressed as offsets from chip-specific WFSS bases, so base constants must match the bus mapping used by HIF.
- RX descriptor extraction uses the compact QCN9274 union member throughout; using these callbacks with a noncompact descriptor would misread fields.
- `ath12k_hal_rx_desc_get_msdu_src_link_qcn9274()` reads source link from a 64-bit TLV tag field, so descriptor tag layout must remain stable.

## Test/Build Signals

Build signals include successful compilation of all four register tables, `kmemdup()` SRNG configuration, and all exported helper declarations in `hal_qcn9274.h`. Runtime signals are QCN9274/IPQ5332/IPQ5424 boot selecting the right register table, SRNG configuration with valid register starts/strides, RX descriptor metadata matching packets, REO TLV64 command/status processing, queue-address cache clear under `dp_lock`, and correct WBM2SW cookie conversion for enabled rings.
