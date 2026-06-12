# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_10_0_2_offset.h

## Purpose

This header is the generated register-offset map for the AMDGPU CLK 10.0.2 clock block. It gives symbolic offsets and base-index selectors for registers in the `clk_clk1_0_SmuClkDec` address block, whose comment records base address `0x5b800`.

The file is declarative hardware contract data. It contains the AMD MIT-style license block, an include guard, address-block comments, and `#define` macros; it has no functions, C types, state, or executable logic.

## Important APIs/Data Structures

The public interface is the set of `mmCLK1_...` register offset macros and matching `..._BASE_IDX` macros.

- Include guard: `_clk_10_0_2_OFFSET_HEADER`.
- Address block: `clk_clk1_0_SmuClkDec`.
- Base address comment: `0x5b800`.
- PLL request register: `mmCLK1_CLK_PLL_REQ`.
- Bypass control registers: `mmCLK1_CLK0_BYPASS_CNTL`, `mmCLK1_CLK1_BYPASS_CNTL`, `mmCLK1_CLK2_BYPASS_CNTL`, and `mmCLK1_CLK3_BYPASS_CNTL`.
- CLK2 status and CLK3 dynamic-frequency/deep-sleep control registers: `mmCLK1_CLK2_STATUS`, `mmCLK1_CLK3_DFS_CNTL`, `mmCLK1_CLK3_DS_CNTL`, and `mmCLK1_CLK3_ALLOW_DS`.
- Current-count registers for clocks 0 through 3: `mmCLK1_CLK0_CURRENT_CNT` through `mmCLK1_CLK3_CURRENT_CNT`.

Every `_BASE_IDX` macro in this file is `1`, so consumers must route these offsets through register base index 1 rather than assuming base index 0.

## Control Flow

There is no runtime control flow. At compile time, the include guard determines whether the macro definitions are emitted. Driver code later expands these macros into numeric register offsets when forming MMIO read or write operations.

The logical ordering mirrors the hardware block layout: PLL setup, per-clock bypass controls, status/DFS/deep-sleep controls, and current-count readback registers.

## Dependencies

The header has no `#include` directives and does not depend on kernel types. Its practical dependencies are external:

- AMDGPU register-access helpers that combine `mm...` offsets with the matching base index.
- The companion field header `clk_10_0_2_sh_mask.h`, which describes bit positions and masks for the registers declared here.
- ASIC-selection code that includes this header only for CLK 10.0.2-compatible hardware.
- The generated AMD register database that acts as the source of truth for the offsets and address-block metadata.

## Integration Points

This file integrates with low-level AMDGPU clock-management code that must program or inspect the CLK 10.0.2 SMU clock decoder. Typical consumers use the PLL request offset with field masks for feedback multiplier and divider programming, bypass-control offsets to select alternate clock paths, deep-sleep control offsets for clock power management, and current-count offsets for measuring or validating clock activity.

Because it supplies only addresses, it is normally paired with `clk_10_0_2_sh_mask.h` and generic register macros such as read-modify-write helpers in the surrounding AMDGPU driver.

## Risks

- Wrong offsets or base indices would make the driver access the wrong hardware register, which can break clock programming or produce misleading clock readbacks.
- The file is generated-style hardware data; manual edits risk drifting from the authoritative ASIC register database.
- Base index `1` differs from several newer CLK headers in this group, so shared code must not assume that clock registers always use base index `0`.
- Some registers appear in the offset header without field definitions in the matching sh-mask header, such as the CLK2 status and CLK3 DFS control entries; consumers need hardware documentation or other generated files before writing those registers.
- Repetitive per-clock names make copy or version-mix errors easy to miss during review.

## Test/Build Signals

- AMDGPU code that includes this header should compile with all `mmCLK1_...` and `_BASE_IDX` macros resolved.
- Register-access call sites should pair these offsets with CLK 10.0.2 field masks and base index 1.
- Hardware bring-up or smoke testing should show stable clock initialization, bypass control behavior, and plausible current-count values on a CLK 10.0.2 ASIC.
- Any generated-header validation should compare the offsets, base index, and address-block metadata against the AMD register source.
