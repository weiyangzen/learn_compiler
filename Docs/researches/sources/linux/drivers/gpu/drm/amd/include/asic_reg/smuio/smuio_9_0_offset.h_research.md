# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_9_0_offset.h

## Purpose

This header defines SMUIO 9.0 register offsets and base-index constants for AMDGPU register access. It maps symbolic `mm...` register names to offsets within the `smuio_smuio_SmuSmuioDec` address block, whose documented base address is `0x5a000`.

It is the address companion to the SMUIO 9.0 shift/mask header. Consumers use these offset macros to select a hardware register and then use field masks from `smuio_9_0_sh_mask.h` to interpret or update fields.

## Important APIs/Data Structures

- Header guard: `_smuio_9_0_OFFSET_HEADER`.
- Register address macros use the generated `mm<REGISTER>` naming style.
- Each register has a paired `mm<REGISTER>_BASE_IDX` macro, and all base indices in this file are `0`.
- ROM control/status registers:
  - `mmROM_CNTL` at `0x0024`.
  - `mmROM_STATUS` at `0x0026`.
  - `mmCGTT_ROM_CLK_CTRL0` at `0x0027`.
  - `mmROM_INDEX`, `mmROM_DATA`, and `mmROM_START` at `0x0028` through `0x002a`.
- ROM software-command registers:
  - `mmROM_SW_CNTL`, `mmROM_SW_STATUS`, and `mmROM_SW_COMMAND` at `0x002b` through `0x002d`.
  - `mmROM_SW_DATA_1` through `mmROM_SW_DATA_64` at contiguous offsets `0x002e` through `0x006d`.
- SVI telemetry/VID registers:
  - `mmSMUSVI0_TEL_PLANE0` at `0x0004`.
  - `mmSMUSVI0_PLANE0_CURRENTVID` at `0x0013`.

There are no functions, structs, or enums. The register table itself is the interface.

## Control Flow

This header has no runtime control flow. In consumers, the typical flow is: select an `mm...` offset, combine it with the base index expected by the register access macro, perform the MMIO/SMN read or write, then apply field masks from the corresponding shift/mask header.

ROM access implies a higher-level sequence outside this file: configure control bits, program an index/start/command register, read or write the software data window, and poll status/done bits. This file only supplies the register locations for that sequence.

## Dependencies

The header has no direct includes. It depends on the SMUIO 9.0 hardware address map and on naming consistency with `smuio_9_0_sh_mask.h`. The offset values are meaningful only when used with the correct SMUIO 9.0 register aperture and AMDGPU register access helpers.

## Integration Points

The ROM register offsets integrate AMDGPU with the SMUIO ROM/SPI access path used for firmware or VBIOS-related reads. The 64-entry `ROM_SW_DATA` window provides a contiguous data payload area for software ROM commands.

The SVI telemetry and current VID offsets integrate with voltage or telemetry reporting paths. They are separate from the ROM range and appear at lower offsets in the same SMUIO address block.

## Risks

- Using this SMUIO 9.0 offset table with a different SMUIO generation can compile successfully while addressing incorrect registers.
- The `ROM_SW_DATA_1` through `ROM_SW_DATA_64` range is contiguous; an off-by-one in code that loops over this window could corrupt command/control registers adjacent to the data payload.
- All `_BASE_IDX` values are `0`; callers that assume a different base index for another aperture would silently address the wrong space.
- The file provides addresses only. It does not encode access width, read/write side effects, required polling, or ownership rules.

## Test/Build Signals

Build signals are straightforward: consumers compile when the expected `mmROM_*`, `mmSMUSVI0_*`, and `_BASE_IDX` macros are present. Runtime validation requires hardware register reads and writes: ROM status polling should behave as expected, software ROM commands should complete, the data window should return coherent data, and SVI telemetry/VID reads should produce plausible values on supported hardware.
