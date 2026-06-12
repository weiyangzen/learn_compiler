# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_offset.h

## Purpose
This generated SMUIO 11.0.6 offset header defines the MMIO register offsets for a small ROM-related subset of the SMUIO block. It provides address constants and base-index constants; field masks live in the companion `smuio_11_0_6_sh_mask.h` header.

## Important APIs/Data Structures
- Include guard: `_smuio_11_0_6_OFFSET_HEADER`.
- Address block comment: `smuio_smuio_SmuSmuioDec` with base address `0x5a000`.
- Register address macros:
  - `mmCGTT_ROM_CLK_CTRL0` at offset `0x00e4`.
  - `mmROM_INDEX` at offset `0x00e5`.
  - `mmROM_DATA` at offset `0x00e6`.
- Base-index macros:
  - `mmCGTT_ROM_CLK_CTRL0_BASE_IDX`.
  - `mmROM_INDEX_BASE_IDX`.
  - `mmROM_DATA_BASE_IDX`.
- All listed base indexes are `0`, meaning they target the first SMUIO address base described by this generated block.

## Control Flow
There is no executable control flow. Driver code uses these macros in register access paths by selecting the address macro for the target register and the corresponding `_BASE_IDX` value for the correct MMIO aperture. A typical ROM read or programming sequence would use `mmROM_INDEX` to select an index and `mmROM_DATA` to read or write data, with clock behavior controlled through `mmCGTT_ROM_CLK_CTRL0`.

## Dependencies
- Requires only preprocessor macro expansion.
- Depends on register-access helpers in AMDGPU code to interpret `mm*` offsets and `_BASE_IDX` values.
- Pairs with `smuio_11_0_6_sh_mask.h` for bit-level layout of the three registers.

## Integration Points
- Used by ASIC-version-specific AMDGPU code that needs SMUIO 11.0.6 ROM clock control or indexed ROM access.
- The offsets are expected to be consumed with macros such as register-read/write helpers that know how to combine base index and register offset.
- The header is intentionally narrow compared with broader SMUIO generations, suggesting this ASIC variant exposes only the ROM subset needed by its users.

## Risks
- Using this offset header with masks from a different SMUIO version can produce address/field mismatches.
- The `mmROM_INDEX` and `mmROM_DATA` pair represent an indexed data path; callers must sequence accesses correctly because the header cannot enforce ordering.
- Since all base indexes are `0`, future expansion to additional SMUIO apertures would require call sites to honor changed `_BASE_IDX` values rather than assuming a single base.

## Test/Build Signals
- No tests are embedded in this generated header.
- Compile-time signal is limited to macro availability.
- Runtime confidence depends on AMDGPU hardware paths that read ROM data or program ROM clock gating on SMUIO 11.0.6 ASICs.
