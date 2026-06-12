# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_5_0_offset.h

## Purpose

This header defines AMDGPU CLK 11.5.0 register offsets for the `clk_clk1_0_SmuClkDec` address block. The block comment records base address `0x5c000`, and the macros provide symbolic register names plus base-index selectors for PLL, bypass, deep-sleep, and current-count registers.

The file is generated-style hardware metadata and contains no executable code.

## Important APIs/Data Structures

The public interface is the `mmCLK1_0_CLK1_...` macro family and matching `_BASE_IDX` macros.

- Include guard: `_clk_11_5_0_OFFSET_HEADER`.
- Address block: `clk_clk1_0_SmuClkDec`.
- Base address comment: `0x5c000`.
- PLL request register: `mmCLK1_0_CLK1_CLK_PLL_REQ`.
- Bypass control registers for clocks 0 through 3.
- CLK3 deep-sleep control and allow registers: `mmCLK1_0_CLK1_CLK3_DS_CNTL` and `mmCLK1_0_CLK1_CLK3_ALLOW_DS`.
- Current-count registers for clocks 0 through 3.

All `_BASE_IDX` values are `0`. The offsets are in the `0x0410` through `0x04aa` range.

## Control Flow

There is no runtime control flow. The preprocessor include guard prevents duplicate macro definitions, and consumers expand the macros into constants for MMIO access.

The register ordering groups setup controls before measurement counters: PLL request, bypass controls, deep-sleep controls, then current-count registers.

## Dependencies

The file has no `#include` directives. Its practical dependencies are:

- `clk_11_5_0_sh_mask.h` for the bit fields associated with these offsets.
- AMDGPU register-access layers that combine offsets with base index `0`.
- ASIC dispatch code that selects CLK 11.5.0 definitions for compatible GPUs.
- The generated AMD register database that should remain synchronized with this file.

## Integration Points

This header integrates with clock programming, power management, and diagnostics for CLK 11.5.0. PLL setup code uses the PLL request offset; bypass-mode code uses the per-clock bypass control offsets; low-power paths use the CLK3 deep-sleep controls; and clock-measurement or validation code reads current-count registers.

The naming resembles CLK 10.0.2, but the prefix and offset/base-index scheme are different, so consumers need the ASIC-specific include path rather than substituting older headers.

## Risks

- Wrong offsets can cause writes to the wrong clock-control register, affecting PLL setup, bypass selection, deep-sleep state, or telemetry.
- The header is generated data; hand changes are risky unless reflected in the source register database.
- Base index `0` differs from CLK 10.0.2's base index `1` and CLK 11.0.0's base index `3`.
- The offset and sh-mask headers must remain aligned; mismatched versions could silently program incorrect fields.
- The repetitive clock-numbered definitions are vulnerable to copy or generator errors.

## Test/Build Signals

- AMDGPU builds should resolve all `mmCLK1_0_CLK1_...` symbols and `_BASE_IDX` macros.
- Static comparison against `clk_11_5_0_sh_mask.h` should show matching register names for PLL, bypass, deep-sleep, and current-count definitions.
- Hardware validation should confirm clock initialization, bypass control, deep-sleep enablement, and current-count readbacks on CLK 11.5.0 hardware.
- Generated-header checks should verify the base address comment, offsets, and base index values against the source register database.
