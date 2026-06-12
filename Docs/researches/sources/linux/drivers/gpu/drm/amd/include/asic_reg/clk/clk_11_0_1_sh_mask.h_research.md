# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_sh_mask.h

## Purpose

This header provides bit-field shifts and masks for the two CLK 11.0.1 registers declared in `clk_11_0_1_offset.h`: the CLK4 PLL request register and the CLK2 current-count register. It allows AMDGPU code to build PLL control values and decode counter readbacks symbolically.

The file is a self-contained generated preprocessor header.

## Important APIs/Data Structures

The exported field macros are:

- Include guard: `_clk_11_0_1_SH_MASK_HEADER`.
- `CLK4_0_CLK4_CLK_PLL_REQ__FbMult_int__SHIFT` and mask `0x000001FFL`.
- `CLK4_0_CLK4_CLK_PLL_REQ__PllSpineDiv__SHIFT` and mask `0x0000F000L`.
- `CLK4_0_CLK4_CLK_PLL_REQ__FbMult_frac__SHIFT` and mask `0xFFFF0000L`.
- `CLK4_0_CLK4_CLK2_CURRENT_CNT__CURRENT_COUNT__SHIFT` and mask `0xFFFFFFFFL`.

The PLL layout matches the common integer multiplier, spine divider, and fractional multiplier pattern used in other CLK headers in this group.

## Control Flow

There is no executable flow. The include guard controls macro visibility at compile time, and driver consumers perform field composition or extraction using shifts and masks.

For the counter field, extraction is effectively a full-register read because the mask covers all 32 bits.

## Dependencies

This header has no direct includes. It is intended to be used with:

- `clk_11_0_1_offset.h` for the PLL request and current-count register addresses.
- AMDGPU register-access and bitfield helper conventions.
- CLK 11.0.1-compatible hardware selected by the surrounding driver.
- The generated register source that defines the field layout.

## Integration Points

PLL fields integrate with CLK4 clock programming code. The current-count field integrates with diagnostics, validation, or clock-measurement paths that need to inspect CLK2 activity. The header can also support logging and register dumps by giving names to the relevant bit ranges.

## Risks

- Bad field constants can make PLL settings invalid or make current-count decoding misleading.
- Callers must bound-check field values themselves; the macros do not prevent oversized values from spilling into adjacent fields before masking.
- Full-width masks such as `0xFFFFFFFFL` should be handled with care in expressions that depend on signedness.
- The header intentionally covers only two registers, so it should not be used as a complete CLK 11.0.1 field map.

## Test/Build Signals

- Compile tests should resolve all CLK 11.0.1 field macros used by clock-management code.
- Static validation can check that each field has both shift and mask macros and that PLL masks align with expected field widths.
- Runtime validation should show stable PLL programming and plausible CLK2 counter values on supported ASICs.
- Generated-header checks should verify these constants against the AMD register database.
