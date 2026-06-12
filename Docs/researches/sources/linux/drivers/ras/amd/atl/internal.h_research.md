# Research: sources/linux/drivers/ras/amd/atl/internal.h

## Purpose
`internal.h` is the private header for the AMD Address Translation Library. It centralizes Data Fabric revision and interleave-mode definitions, global configuration structures, address-translation context structures, helper prototypes, PRM hooks, bit-manipulation utilities, debug helpers, and MI300 constants.

## Important APIs/Data Structures
- Enums `df_revisions` and `intlv_modes` describe supported Data Fabric generations and hardware interleave encodings.
- `struct df4p5_denorm_ctx` stores DF4.5 non-power-of-two denormalization search state.
- `struct df_flags` and `struct df_config` describe global Data Fabric masks, shifts, map counts, DRAM hole base, and quirks.
- `struct dram_addr_map` stores raw and decoded DRAM address-map metadata, including remap arrays and interleave counts.
- `struct addr_ctx_inputs` and `struct addr_ctx` carry input and working translation state.
- Prototypes connect access, system discovery, map lookup, denormalization, dehashing, UMC conversion, PRM, and base/hole helpers.
- Inline helpers `expand_bits()` and `remove_bits()` manipulate address bitfields.

## Control Flow
- This header has no standalone runtime flow.
- Translation code builds an `addr_ctx`, fills map and fabric metadata, calls denormalization/dehash helpers, and uses the inline bit helpers for address reconstruction.
- PRM calls resolve to `prm_umc_norm_to_sys_addr()` when configured or `-ENODEV` when not configured.

## Dependencies
- Linux bitfield/bitops/RAS headers.
- AMD NB and node architecture headers.
- Local `reg_fields.h` for hardware field macros.

## Integration Points
- Shared by all ATL source files in this work item and by additional ATL objects named in the Makefile.
- Exposes `norm_to_sys_addr()` and `convert_umc_mca_addr_to_sys_addr()` to the decoder registration path.
- Supplies `df_cfg` as the global cross-file configuration object.

## Risks
- Interleave-mode enum values are mapped directly to hardware encodings except special cases above `0x20`; changing them would break register decoding.
- Bit helper misuse with invalid bit ranges triggers warnings and can corrupt address reconstruction.
- Global masks and shifts in `df_cfg` must match the detected Data Fabric revision or all downstream translation math is wrong.
- The non-PRM inline stub returns `-ENODEV` as an unsigned long, so callers must treat error-valued addresses carefully.

## Test/Build Signals
- Header consistency is tested by compiling all ATL objects together.
- Translation tests should validate `expand_bits()` and `remove_bits()` behavior indirectly across all denormalization modes.
- Configurations with and without `CONFIG_AMD_ATL_PRM` should compile and exercise the correct PRM declaration/stub.
