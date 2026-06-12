# Research: sources/linux/drivers/ras/amd/atl/reg_fields.h

## Purpose
`reg_fields.h` centralizes Data Fabric register bitfield definitions used by the AMD Address Translation Library. It maps DF2, DF3, DF3.5, DF4, and DF4.5 register layouts to `GENMASK()`/`BIT()` constants so translation code can extract address-map, fabric-ID, interleave, hash, offset, and revision fields consistently.

## Important APIs/Data Structures
- There are no functions; the file exports preprocessor masks such as `DF2_COH_ST_FABRIC_ID`, `DF4_BASE_ADDR`, `DF4p5_HASH_CTL_4K`, `DF3_NODE_ID_MASK`, and `DF4_SOCKET_ID_SHIFT`.
- Comments document register access type, register offset/name, generation, field name, and bit positions.
- Naming convention distinguishes common `DF_` fields from generation-introduced `DFx_` fields.

## Control Flow
This header has no runtime control flow. Its definitions are consumed by ATL modules via `FIELD_GET()` and related bit helpers. `system.c` uses fabric-ID and revision fields to populate `df_cfg`; `map.c` uses address map, interleave, remap, and offset fields; other ATL address-normalization paths use hash and MMIO-hole fields.

## Dependencies
The masks require Linux bit macros (`GENMASK`, `BIT`) through the including source's headers. Correctness depends on AMD Data Fabric register specifications matching the documented bit positions.

## Integration Points
It is a shared contract between ATL register-reading code and the raw DF registers read through `df_indirect_read_*()`. Changes here affect address translation, system topology detection, DRAM hole handling, hash interleave interpretation, and DF revision gating.

## Risks
Because fields differ subtly by DF generation, using a mask with the wrong `df_cfg.rev` can silently produce wrong node IDs, map boundaries, or interleave modes. The `DF4_HI_ADDR_OFFSET` mask intentionally includes reserved bits for simplicity; this follows reference behavior but depends on reserved bits being harmless in practice.

## Test/Build Signals
Build failures would appear as missing masks when ATL code references the header. Runtime validation comes indirectly through successful `get_df_system_info()`, `get_address_map()`, and address translations across DF generations, plus debug traces that expose decoded register values.
