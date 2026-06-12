# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_sh_mask.h

## Purpose

This header is the generated bit-field map for AMDGPU CLK 10.0.2 registers. It provides compile-time shifts and masks for selected fields in the `clk_clk1_0_SmuClkDec` clock block so driver code can compose and decode 32-bit register values without hard-coded bit positions.

The file is declarative: it contains only license text, an include guard, register comments, and preprocessor macros.

## Important APIs/Data Structures

The public interface is the macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

- Include guard: `_clk_10_0_2_SH_MASK_HEADER`.
- PLL request fields for `CLK1_CLK_PLL_REQ`: integer feedback multiplier, PLL spine divider, and fractional feedback multiplier.
- Bypass-control fields for clocks 0 through 3: `CLK*_BYPASS_SEL` at shift `0x0` and `CLK*_BYPASS_DIV` at shift `0x10`.
- Deep-sleep control for CLK3: `CLK3_DS_DIV_ID` and `CLK3_ALLOW_DS`.
- Current-count readback fields for clocks 0 through 3: `CURRENT_COUNT` occupying the full 32-bit register.

The masks use `L`-suffixed constants, including full-width masks such as `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow. Inclusion is controlled by `_clk_10_0_2_SH_MASK_HEADER`; consumers perform the operational flow by masking, shifting, and writing register values through AMDGPU MMIO helpers.

The intended usage pattern is: read or prepare a register value, clear bits with the field mask, insert a shifted field value, then write the value to the offset provided by `clk_10_0_2_offset.h`.

## Dependencies

This header is self-contained from a C preprocessing perspective. Practical dependencies include:

- The matching offset header `clk_10_0_2_offset.h` for register addresses and base index 1.
- AMDGPU helper macros or inline functions that apply masks and shifts during register updates.
- CLK 10.0.2-compatible hardware, because the field layout is an ASIC-specific contract.
- Hardware register-generation inputs that must stay synchronized with this file.

## Integration Points

The PLL fields integrate with clock-setup paths that program integer and fractional feedback multipliers and the spine divider. Bypass fields integrate with mode-switching or fallback clock-source selection code. CLK3 deep-sleep fields integrate with power-management code that controls low-power clock behavior. Current-count masks integrate with diagnostics or validation code that reads clock counters.

The header must be selected together with the corresponding CLK 10.0.2 offset header; using these masks with another CLK generation can silently target incompatible fields.

## Risks

- A wrong shift or mask can program incorrect clock-divider, bypass, or PLL values, causing unstable clocks or incorrect telemetry.
- Field widths are not enforced by types; callers must ensure values fit before shifting them into place.
- Full-width `0xFFFFFFFFL` masks rely on normal C integer conversions, so consumers should avoid signedness assumptions.
- This file does not define masks for every offset in `clk_10_0_2_offset.h`; code touching unrepresented registers needs another source for bit semantics.
- Generated repetitive fields can hide one-off errors across clock indices.

## Test/Build Signals

- AMDGPU builds should resolve every referenced CLK 10.0.2 field macro without duplicate macro warnings.
- Static checks can confirm each field has both a `__SHIFT` and `_MASK` macro and that repeated bypass/current-count fields remain consistent across clock indices.
- Runtime signals include successful clock initialization, expected bypass behavior, stable CLK3 deep-sleep control, and plausible current-count readings on supported hardware.
- Hardware register-database comparison is the strongest direct validation for these constants.
