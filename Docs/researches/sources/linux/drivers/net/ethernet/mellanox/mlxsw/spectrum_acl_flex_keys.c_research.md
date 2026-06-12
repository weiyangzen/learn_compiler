# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_keys.c

## Purpose
This file defines Spectrum ACL flexible-key element layouts and hardware block encoders. It maps logical AFK elements such as MAC addresses, VLAN fields, IP addresses, L4 ports, VR IDs, TCP flags, and packet type to hardware key block encodings for Spectrum-1, Spectrum-2/3, and Spectrum-4.

## Important APIs/Data Structures
The primary exported data are `mlxsw_sp1_afk_ops`, `mlxsw_sp2_afk_ops`, and `mlxsw_sp4_afk_ops`. Each ops table provides a block list, block count, block encoder, and block clear callback to the core AFK library.

The file contains many `struct mlxsw_afk_element_inst` arrays describing where each logical element lives within a block. `mlxsw_sp1_afk_blocks`, `mlxsw_sp2_afk_blocks`, and `mlxsw_sp4_afk_blocks` map hardware block IDs to those element layouts. Spectrum-2/4 use 36-bit block values and `mlxsw_sp2_afk_blocks_layout` to pack twelve blocks into the hardware key/mask buffer.

## Control Flow
There is no dynamic initialization. AFK core selects one of the exported ops tables and uses the block definitions to choose key blocks that cover requested element usage. During rule encoding, Spectrum-1 copies 16-byte blocks linearly, while Spectrum-2/4 read a 36-bit block value and set it into a packed output buffer at generation-specific offsets and shifts. Clearing a block writes zeros through the same layout.

## Dependencies
The file depends on `spectrum.h`, `item.h`, and `core_acl_flex_keys.h`. It uses `MLXSW_AFK_ELEMENT_INST_*` macros, `MLXSW_AFK_BLOCK*` macros, and `MLXSW_ITEM64` helpers for packed bitfield access.

## Integration Points
`spectrum_acl.c` creates the AFK object with the ops selected in `mlxsw_sp->afk_ops`. TCAM and A-TCAM code later call AFK helpers to encode `rulei->values` into hardware key and mask buffers. Bloom filter and ERP logic rely on the encoded Spectrum-2/4 key layout, especially the 36-bit block ordering.

## Risks
The block layouts are hardware ABI data. Incorrect offsets, shifts, or high-entropy flags can make TCAM matches wrong or reduce A-TCAM effectiveness. Spectrum-4 reuses Spectrum-2 block packing but changes some block IDs and element widths, so generation selection must be correct. The encoder warns on out-of-range block indices but otherwise silently leaves output unchanged.

## Test/Build Signals
Build signals include exported AFK ops resolving for all supported Spectrum generations. Runtime signals include successful key-info selection for flower and multicast rules, correct hardware matching for IPv4/IPv6/MAC/L4 fields, and no `WARN_ON` from invalid block indices during rule programming.
