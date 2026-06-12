# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_15_0_0_offset.h

## Purpose

This header defines AMDGPU CLK 15.0.0 register offsets for the `clk_clk8_0_SmuClkDec` address block. The block comment records base address `0x6e000`, and the register set focuses on deep-sleep controls, bypass controls, tick-count configuration/status, and current-count readbacks for clocks 0 through 4.

The file uses SPDX/MIT license style and is generated-style preprocessor data.

## Important APIs/Data Structures

The public interface is the `regCLK8_...` macro family and matching `_BASE_IDX` macros.

- Include guard: `_clk_15_0_0_OFFSET_HEADER`.
- Address block: `clk_clk8_0_SmuClkDec`.
- Base address comment: `0x6e000`.
- Deep-sleep control registers: `regCLK8_CLK0_DS_CNTL` through `regCLK8_CLK4_DS_CNTL`.
- Bypass control registers: `regCLK8_CLK0_BYPASS_CNTL` through `regCLK8_CLK4_BYPASS_CNTL`.
- Tick counter registers: `regCLK8_CLK_TICK_CNT_CONFIG_REG` and `regCLK8_CLK_TICK_CNT_STATUS`.
- Current-count registers: `regCLK8_CLK0_CURRENT_CNT` through `regCLK8_CLK4_CURRENT_CNT`.

All `_BASE_IDX` values are `0`. This header uses the `reg` prefix rather than the older `mm` prefix used in the CLK 10/11 headers in this group.

## Control Flow

There is no runtime control flow. The include guard controls macro definition at compile time; all behavior occurs in consumers that expand these constants into register-access operations.

The register order groups DS controls first, bypass controls second, tick-count registers third, and current-count registers last.

## Dependencies

The header has no direct includes. Practical dependencies include:

- `clk_15_0_0_sh_mask.h` for the fields inside the DS, bypass, and tick-count configuration registers.
- AMDGPU register-access code that accepts the `regCLK8_...` naming convention and base index `0`.
- ASIC-selection code for CLK 15.0.0 hardware.
- The AMD register-generation source that defines the offsets.

## Integration Points

CLK 15.0.0 consumers use these offsets in clock power-management and measurement paths. DS control offsets configure divisor and allow bits for clocks 0 through 4. Bypass offsets select bypass sources. Tick-count config/status and current-count offsets support measuring clock activity or validating clock programming.

The expanded five-clock coverage and `regCLK8` prefix distinguish this generation from CLK1/CLK3/CLK4 headers, so integration code must use generation-specific names.

## Risks

- Prefix changes from `mm` to `reg` can break code that assumes older AMD register macro naming.
- Using this offset header with masks from another generation would target incompatible fields.
- Current-count status has an offset here but no field masks in the companion sh-mask header, so consumers need separate knowledge before decoding it.
- The register set covers five clocks rather than four, which can expose loop-bound or array-size assumptions in shared code.
- As generated hardware-contract data, manual edits can cause subtle MMIO access bugs.

## Test/Build Signals

- Build coverage should resolve all `regCLK8_...` offset and base-index macros used by CLK 15.0.0 code.
- Static checks should confirm field coverage with `clk_15_0_0_sh_mask.h` for DS, bypass, and tick-count config registers.
- Runtime validation should confirm DS and bypass programming works for clocks 0 through 4 and that tick/current counters report plausible values.
- Generated-header comparison should verify offsets, base index `0`, and the `clk_clk8_0_SmuClkDec` metadata.
