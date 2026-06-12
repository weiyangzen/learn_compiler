# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_1_offset.h

## Purpose

This header is the AMDGPU CLK 11.0.1 register-offset map for a small CLK4 register subset. It defines offsets and base indices for the CLK4 PLL request register and the CLK2 current-count readback register.

Unlike older nearby CLK headers, this file does not include an address-block comment; the macro names and values still encode the register contract used by driver code.

## Important APIs/Data Structures

The public interface is:

- Include guard: `_clk_11_0_1_OFFSET_HEADER`.
- `mmCLK4_0_CLK4_CLK_PLL_REQ`: offset `0x460e`, base index `0`.
- `mmCLK4_0_CLK4_CLK2_CURRENT_CNT`: offset `0x467f`, base index `0`.

The macro family uses `mmCLK4_0_...` names, distinguishing it from the CLK3 names in 11.0.0 and the CLK1 names in 10.0.2/11.5.0.

## Control Flow

The header has no runtime control flow. Its only compile-time control is the include guard. Consumers use the macros as constants when reading or writing MMIO registers.

The file presents the PLL programming offset first and the current-count measurement offset second, matching the companion sh-mask header.

## Dependencies

There are no `#include` dependencies. Operational dependencies include:

- The companion `clk_11_0_1_sh_mask.h` field definitions.
- AMDGPU register-access helpers that understand `mm...` offsets and base-index metadata.
- ASIC-selection logic that uses this header only for the CLK 11.0.1 layout.
- The hardware register database from which these generated constants originate.

## Integration Points

The PLL request offset integrates with clock programming paths that set CLK4 PLL feedback values. The current-count offset integrates with telemetry or validation paths that measure CLK2 activity by reading a 32-bit counter.

Both registers use base index `0`, so code shared with CLK 11.0.0 must account for the different base-index policy.

## Risks

- Offset values are much larger than the compact offsets in CLK 11.0.0, so consumers must not assume all clock headers express offsets relative to the same base convention.
- Pairing these offsets with another generation's masks could compile but decode or program the wrong fields.
- The limited register subset means missing symbols are expected for other clock controls; consumers need the correct header for their target block.
- Manual edits can desynchronize the driver from hardware register definitions.

## Test/Build Signals

- Build coverage should confirm users can resolve both CLK 11.0.1 offset macros and base-index macros.
- Static review should verify `clk_11_0_1_sh_mask.h` uses matching register names for PLL request and current-count fields.
- Runtime checks should show correct PLL setup and plausible CLK2 current-count readback on matching hardware.
- Generated consistency checks should compare offsets `0x460e` and `0x467f` and base index `0` with the source register data.
