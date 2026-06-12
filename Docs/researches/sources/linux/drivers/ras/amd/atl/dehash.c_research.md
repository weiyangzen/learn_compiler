# Research: sources/linux/drivers/ras/amd/atl/dehash.c

## Purpose
`dehash.c` reverses Data Fabric address hashing after denormalization. It conditionally flips interleave-related physical address bits based on DF revision, interleave mode, hash-control bits, and MI300-specific channel/die hash formulas.

## Important APIs/Data Structures
- Entry point `dehash_address(struct addr_ctx *ctx)`.
- Revision/mode helpers: `df2_dehash_addr()`, `df3_dehash_addr()`, `df3_6chan_dehash_addr()`, `df4_dehash_addr()`, `df4p5_dehash_addr()`, and `mi300_dehash_addr()`.
- Uses `ctx->ret_addr`, `ctx->map.intlv_mode`, `ctx->map.ctl`, `ctx->map.intlv_bit_pos`, `ctx->map.num_intlv_chan`, `ctx->map.total_intlv_chan`, and `ctx->map.num_intlv_dies`.

## Control Flow
- `dehash_address()` switches on the address map interleave mode.
- No-hash modes and modes whose hashing was handled during coherent-station ID calculation return immediately.
- DF2/DF3/DF4 helpers compute hashed-bit parity from selected address bits and hash-control enables, then flip the original interleave bit if calculated and current bits differ.
- DF3 6-channel mode handles three interleave bits with non-power-of-two positioning and 2M/1G hash controls.
- DF4.5 power-of-two modes build a rehash vector based on total channels and 1K/2K layout, then process only the needed physical address bits.
- MI300 mode iterates channel bits and die bits using MI300 hash-control formulas and flips base bits as needed.

## Dependencies
- `internal.h` for `struct addr_ctx`, interleave modes, ATL debug helpers, bit helpers, and register field definitions.
- Hash-control field macros from `reg_fields.h`.
- Denormalization must have already inserted interleave/coherent-station bits into `ctx->ret_addr`.

## Integration Points
- Called by `norm_to_sys_addr()` in `core.c`.
- Complements `denormalize.c`; several non-power-of-two modes are intentionally dehashed during denormalization rather than here.
- Depends on address-map metadata populated by the ATL map/system code.

## Risks
- Missing or misclassified interleave modes return `-EINVAL` and fail translation.
- Bit-position formulas are highly hardware-specific; small mask or shift errors silently produce wrong system physical addresses.
- Some modes intentionally return without work because hashing is handled earlier; changing denormalization without updating this dispatch could double-apply or skip hashing.
- MI300 paths depend on `num_intlv_chan` and `num_intlv_dies` being valid powers of two for `ilog2()`.

## Test/Build Signals
- Compile coverage depends on `CONFIG_AMD_ATL`.
- Runtime debug for unsupported modes comes through `atl_debug_on_bad_intlv_mode()`.
- Unit-style validation should compare translated addresses against hardware-known examples for every switch case, especially DF4.5 and MI300.
