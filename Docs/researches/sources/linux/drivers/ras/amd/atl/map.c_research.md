# Research: sources/linux/drivers/ras/amd/atl/map.c

## Purpose
`map.c` is the AMD Address Translation Library component that reads Data Fabric DRAM address map registers and turns them into a normalized `struct dram_addr_map` inside an `addr_ctx`. It supports DF2, DF3, DF3.5, DF4, and DF4.5/MI300-era register layouts, including interleave mode decoding, normalized-offset selection, coherent-station remap tables, and validation of supported interleave geometry.

## Important APIs/Data Structures
- Public entry point: `int get_address_map(struct addr_ctx *ctx)`.
- Core state: `ctx->map` stores raw map registers (`base`, `limit`, `ctl`, `intlv`), decoded `intlv_mode`, remap arrays, and derived interleave counts/bit positions.
- Global dependency: `df_cfg` supplies Data Fabric revision, node/socket/die masks, coherent-station map count, and MI300 heterogeneity flags.
- Register helpers: `df_indirect_read_instance()` and `df_indirect_read_broadcast()` fetch DF registers; `FIELD_GET()` extracts masks from `reg_fields.h`.
- Validation helpers: `get_intlv_mode()`, `get_num_intlv_chan()`, `calculate_intlv_bits()`, `validate_address_map()`, and `map_bits_valid()`.

## Control Flow
`get_address_map()` first calls `get_address_map_common()`, which finds the coherent station fabric ID, searches DRAM offset registers to pick the active map, reads the generation-specific address map registers, rejects invalid maps, and subtracts any normalized offset from `ctx->ret_addr`. It then calls `get_global_map_data()` to decode interleave mode, special DF3 six-channel remap data, interleave address bit position, die/socket interleave counts, and total interleave bit width. Finally it dumps debug state and calls `validate_address_map()` to reject inconsistent map/mode combinations.

The generation-specific readers are separated by DF revision: DF2/DF3 use D18F0 base/limit registers, DF3 adds DfGlobalCtl, DF4 uses D18F7xE00/E04/E08/E0C plus 4-bit remap entries, and DF4.5 uses D18F7x200/E-style successors plus 5-bit remap entries. DF4.5 interleave modes are either returned directly for known ranges or shifted by `0x20` to make otherwise overlapping encodings unique.

## Dependencies
This file depends on ATL internals from `internal.h`, field masks from `reg_fields.h`, Linux bit helpers, and DF indirect-access helpers implemented elsewhere in the ATL library. It assumes `get_df_system_info()` has populated `df_cfg` before address translation runs.

## Integration Points
The decoded map is consumed by later normalized-to-system address translation stages in the ATL stack. `umc.c` reaches this path through `convert_umc_mca_addr_to_sys_addr()` fallback translation when PRM is unavailable or returns an error. MI300-specific behavior is gated by `df_cfg.rev == DF4p5 && df_cfg.flags.heterogeneous`, matching setup done in `system.c`.

## Risks
The main risks are register-layout drift across DF revisions, unsupported interleave modes returning `-EINVAL`, and subtle off-by-one errors when DRAM offsets map `ctx->ret_addr` into a nonzero map. Remap arrays deliberately use `0xff` as a sentinel because zero is a valid remap entry. Validation is conservative and may reject hardware modes not encoded in the switch table.

## Test/Build Signals
Build coverage requires `CONFIG_AMD_ATL` and successful compilation with the rest of the ATL objects that define `addr_ctx`, `df_cfg`, interleave constants, and DF accessors. Runtime signals include `pr_debug()` map dumps, `atl_debug()` messages for invalid offsets or inconsistent maps, and successful conversion of UMC MCA addresses on systems spanning DF2 through DF4.5.
