# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_sh_mask.h

## Purpose

This header defines the shifts and masks for CLK 11.5.0 fields in the `clk_clk1_0_SmuClkDec` block. It lets AMDGPU code program PLL feedback fields, per-clock bypass controls, CLK3 deep-sleep controls, and current-count readback fields with symbolic constants.

The file is declarative preprocessor data with no functions or runtime state.

## Important APIs/Data Structures

The public interface uses `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macros.

- Include guard: `_clk_11_5_0_SH_MASK_HEADER`.
- `CLK1_0_CLK1_CLK_PLL_REQ` fields: `FbMult_int` and `FbMult_frac`. Unlike CLK 10.0.2, this header does not expose a `PllSpineDiv` field for this register.
- Bypass fields for clocks 0 through 3: `CLK*_BYPASS_SEL` and `CLK*_BYPASS_DIV`.
- CLK3 deep-sleep fields: `CLK3_DS_DIV_ID` and `CLK3_ALLOW_DS`.
- Current-count fields for clocks 0 through 3, each using full-register `CURRENT_COUNT` masks.

## Control Flow

There is no runtime control flow. Driver code includes the header and uses these constants to build or decode register values. For writable fields, the usual flow is a read-modify-write operation against the matching offset in `clk_11_5_0_offset.h`.

## Dependencies

The header is self-contained at preprocessing time. It depends operationally on:

- `clk_11_5_0_offset.h` for the register offsets and base index `0`.
- AMDGPU bitfield and MMIO access conventions.
- ASIC-specific code that selects CLK 11.5.0-compatible definitions.
- The hardware register database that defines this ASIC generation's field layout.

## Integration Points

The PLL fields integrate with clock setup code that chooses integer and fractional feedback multipliers. Bypass fields integrate with control paths that select alternate sources or divisors for clocks 0 through 3. Deep-sleep fields integrate with power-management paths for CLK3. Current-count fields integrate with clock telemetry, validation, and debugging.

This header is the semantic partner to the CLK 11.5.0 offset header; the names intentionally match the `mmCLK1_0_CLK1_...` register offsets after dropping the `mm` prefix.

## Risks

- Missing or changed PLL fields compared with earlier generations are significant; code shared with CLK 10.0.2 must not assume `PllSpineDiv` exists here.
- Incorrect masks can destabilize clock setup or power-management behavior.
- The macros do not enforce field value ranges before shifting.
- Full-width current-count masks require care in signed integer contexts.
- Version mixing with another CLK generation may compile but corrupt field interpretation.

## Test/Build Signals

- Build coverage should confirm all CLK 11.5.0 field macros referenced by driver code exist.
- Static review should compare the field set to the offset header and note the intentional absence of a PLL spine-divider field.
- Runtime validation should show expected PLL behavior, bypass selection, CLK3 deep-sleep behavior, and current-count measurements on supported hardware.
- Generated-register validation should compare these masks and shifts against the AMD source database.
