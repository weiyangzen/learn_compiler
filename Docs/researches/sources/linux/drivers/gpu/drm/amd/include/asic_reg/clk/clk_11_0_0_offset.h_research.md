# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/clk/clk_11_0_0_offset.h

## Purpose

This header maps the small AMDGPU CLK 11.0.0 register subset used by the `clk_clk3_0_SmuClkDec` address block. It defines symbolic offsets and base-index macros for the CLK3 PLL request register and the CLK2 DFS control register, with the address-block comment recording base address `0x5c800`.

The file is generated-style register metadata, not executable code.

## Important APIs/Data Structures

The public API consists of two `mmCLK3_0_...` offset macros and their matching base-index macros.

- Include guard: `_clk_11_0_0_OFFSET_HEADER`.
- Address block: `clk_clk3_0_SmuClkDec`.
- Base address comment: `0x5c800`.
- `mmCLK3_0_CLK3_CLK_PLL_REQ`: offset `0x000e`, base index `3`.
- `mmCLK3_0_CLK3_CLK2_DFS_CNTL`: offset `0x0054`, base index `3`.

Both defined registers use base index `3`, which is a key part of the register-addressing contract for this generation.

## Control Flow

There is no runtime control flow. The include guard controls preprocessor emission, and consumers expand these constants into numeric operands for register access.

The file order presents the PLL request register first and the CLK2 DFS control register second, matching the small field set described in the companion sh-mask header.

## Dependencies

This header has no includes and no direct dependency on C types. Its practical dependencies are:

- AMDGPU SOC/register access helpers that understand `mm...` offsets and `_BASE_IDX` values.
- `clk_11_0_0_sh_mask.h` for the fields inside these two registers.
- ASIC-specific code that chooses the CLK 11.0.0 register layout and base index.
- The generated register database that supplies the offsets and base-address metadata.

## Integration Points

Clock initialization and tuning code can use `mmCLK3_0_CLK3_CLK_PLL_REQ` to program or inspect PLL feedback fields through the matching masks. Dynamic-frequency scaling code can use `mmCLK3_0_CLK3_CLK2_DFS_CNTL` to configure the CLK2 divider.

The base index `3` means this header integrates with register-access layers that can select the correct MMIO block instance, not just add an offset to a single global base.

## Risks

- Misusing base index `3` as a raw offset component, or ignoring it, can redirect accesses to the wrong register block.
- The header exposes only two registers, so consumers must not infer broader CLK 11.0.0 coverage from this file.
- Mixing this offset file with masks from a different CLK generation would make field operations unreliable.
- Manual changes are risky because these values are hardware contracts and likely generated from AMD register definitions.

## Test/Build Signals

- Compile coverage should confirm both offset macros and both `_BASE_IDX` macros are available to CLK 11.0.0 consumers.
- Register-access review should confirm the companion CLK 11.0.0 shift/mask header is used with these offsets.
- Hardware bring-up should show PLL and CLK2 DFS programming works on ASICs that use this clock-block layout.
- Generated-header consistency checks should compare the offsets and base index `3` against the source register database.
