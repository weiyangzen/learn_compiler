# Research: sources/linux/drivers/net/wireless/ath/ath11k/hal_tx.c

## Purpose
`hal_tx.c` implements TX-side HAL helpers for building TCL data command descriptors, programming the DSCP-to-TID hardware table, and initializing TCL data ring entries with TLV headers. It translates `struct hal_tx_info` into the packed descriptor format consumed by hardware.

## Important APIs/Data Structures
The file defines a static default `dscp_tid_map` with 64 DSCP entries mapped in groups of eight to TIDs zero through seven. `ath11k_hal_tx_cmd_desc_setup()` fills `struct hal_tcl_data_cmd` using `struct hal_tx_info`, including buffer address, return buffer manager, software cookie, descriptor type, encapsulation, encryption, search flags, checksum/other flags, TID, LMAC id, DSCP table index, AST search index, and cache set number.

`ath11k_hal_tx_set_dscp_tid_map()` programs the hardware DSCP/TID map table. `ath11k_hal_tx_init_data_ring()` walks all entries in a TCL data SRNG and initializes each TLV header as a `HAL_TCL_DATA_CMD` descriptor.

## Control Flow
TX descriptor setup is a straight packing path: split DMA address into low/high fields, write the cookie and RBM, populate info words with `FIELD_PREP`, clear `info4`, and optionally call the hardware mesh-enable op when `ti->enable_mesh` is set.

DSCP/TID programming reads the TCL common control register, enables map programming, packs eight three-bit TID values into each 24-bit chunk of `hw_map_val`, writes six 32-bit words to the selected table address, then disables programming again. Ring initialization obtains SRNG params and entry size, then advances through the ring base memory writing a TLV header into each entry.

## Dependencies
The file includes `hal_desc.h`, `hal.h`, `hal_tx.h`, and `hif.h`. It relies on descriptor masks from `hal_desc.h`, register offsets from `hal.h`, `ath11k_hif_read32()` and `ath11k_hif_write32()` for MMIO, SRNG helpers for entry size/params, and optional `ab->hw_params.hw_ops->tx_mesh_enable()`.

## Integration Points
Data path TX code prepares `struct hal_tx_info` and calls `ath11k_hal_tx_cmd_desc_setup()` before posting TCL commands. Hardware initialization or configuration code calls `ath11k_hal_tx_set_dscp_tid_map()` to set QoS classification tables. SRNG setup code calls `ath11k_hal_tx_init_data_ring()` so TCL ring entries already contain the correct TLV tag and descriptor length before runtime posting.

## Risks
Descriptor packing is sensitive to DMA address width, field sizes, and caller-provided lengths/offsets. The DSCP/TID programming routine copies three bytes per eight DSCP values into a byte array and then writes it back as `u32` chunks; this assumes the intended little-endian packing and sufficient alignment for the platform. The table id is used directly in the address calculation, so callers must bound it to valid hardware table indexes. Mesh enable depends on a hardware op pointer being valid when `enable_mesh` is set.

## Test/Build Signals
Build coverage comes from descriptor and register macro consistency. Runtime signals include successful TX traffic, correct QoS/TID classification, no DMA mapping or TCL descriptor errors downstream, and working mesh TX on hardware that enables it. Focused checks include TX with several DSCP values, encrypted/native/raw encapsulation cases, and TCL ring initialization during device bring-up.
