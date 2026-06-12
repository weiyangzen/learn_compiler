# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_sh_mask.h

## Purpose

This header defines bit shifts and masks for the CLK 11.0.0 registers listed in `clk_11_0_0_offset.h`. It lets AMDGPU code construct and decode values for the CLK3 PLL request register and CLK2 DFS divider field without embedding numeric bit positions in driver logic.

The file is purely preprocessor data.

## Important APIs/Data Structures

The public interface is the field macro set for two registers:

- Include guard: `_clk_11_0_0_SH_MASK_HEADER`.
- `CLK3_0_CLK3_CLK_PLL_REQ`: `FbMult_int` at shift `0x0`, `PllSpineDiv` at shift `0xc`, and `FbMult_frac` at shift `0x10`.
- `CLK3_0_CLK3_CLK2_DFS_CNTL`: `CLK2_DIVIDER` at shift `0x0` with mask `0x0000007FL`.

The PLL masks match the common layout seen in nearby clock generations: a 9-bit integer feedback multiplier, a 4-bit spine divider, and a high 16-bit fractional feedback multiplier.

## Control Flow

There is no executable control flow. C code includes the header, then uses the constants in normal read-modify-write expressions. A typical consumer masks out a field, shifts a bounded value into position, and writes the result to the corresponding `mmCLK3_0_...` offset.

## Dependencies

The header has no `#include` directives. It depends operationally on:

- `clk_11_0_0_offset.h` for the register offsets and base index `3`.
- AMDGPU register helper macros that safely combine masks and shifts.
- CLK 11.0.0 hardware compatibility.
- The generator or register database that guarantees field names align with the offset header.

## Integration Points

The PLL request fields integrate with clock programming paths that calculate PLL feedback settings. The DFS divider field integrates with dynamic-frequency scaling code for CLK2. The header is also useful to debug or trace register values because it documents which bits correspond to the clock-control fields.

## Risks

- Incorrect masks can cause invalid PLL or DFS divider values to be programmed, which may destabilize clock operation.
- There is no type-level range checking for field values before shifting.
- This header covers only fields for the two registers present in the offset header; other CLK 11.0.0 registers are outside its scope.
- The `L` suffix follows generated AMD register-header convention but should not be treated as a semantic type guarantee by consumers.

## Test/Build Signals

- AMDGPU CLK 11.0.0 users should compile with all referenced field macros resolved.
- Static review should confirm each register field has both shift and mask definitions.
- Hardware validation should confirm PLL programming and CLK2 DFS divider changes produce expected clock behavior.
- Generated-header comparison should flag any drift from the authoritative field layout.
