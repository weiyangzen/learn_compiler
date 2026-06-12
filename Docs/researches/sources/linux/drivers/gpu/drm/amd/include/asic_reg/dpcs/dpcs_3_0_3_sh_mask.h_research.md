# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_3_sh_mask.h

## Purpose

This generated AMDGPU register header defines bitfield shift and mask constants for DPCS 3.0.3 registers. It complements `dpcs_3_0_3_offset.h`: the offset header tells code which register to access, while this file tells code how to pack, extract, set, clear, and test individual fields in those registers.

The file is data-only. It contains no functions, types, runtime state, or side effects.

## Important APIs/Data Structures

- Each field is represented by a `__SHIFT` macro and a corresponding `_MASK` macro. Example pattern: `RDPCSTX0_RDPCSTX_CNTL__RDPCS_TX_FIFO_EN__SHIFT` plus `RDPCSTX0_RDPCSTX_CNTL__RDPCS_TX_FIFO_EN_MASK`.
- `DPCSTX0_*` and `DPCSTX1_*` field groups cover symbol clock gating/enabling, TX PLL update request/pending state, data swap/order controls, FIFO enable/start, soft reset, CBUS delay/reset, interrupt status/clear/masks, PLL update address/data, and one `DPCSTX0_DPCSTX_DEBUG_CONFIG` debug CBUS-disable field.
- `RDPCSTX0_*` and `RDPCSTX1_*` field groups cover CBUS/SRAM/TX soft reset, per-lane FIFO enables, clock enables/status bits, interrupt/toggle status and masks, PLL update data, CR address/data, SRAM power controls, scratch/spare data, CR-convert FIFO status, DMCU DPALT controls, DPALT driver access, and extensive PHY control fields.
- PHY fields include reset/power sequencing, loopback, per-lane TX reset/disable/ready/data/req/ack handshakes, lane termination/invert/protection controls, per-lane rate/width/detect-RX controls, lane P-state/MPLL enable, DPALT disable/ack, reference clock request/enable, MPLLB fractional/SSC/divider/calibration controls, fuse-derived equalization values, and RX load values.
- `DPCSSYS_CR0_*` and `DPCSSYS_CR1_*` expose the CR address/data field masks for the system CR windows.

## Control Flow

There is no executable control flow. The organization mirrors register blocks:

1. DPCSTX instance 0 fields.
2. RDPCSTX instance 0 fields.
3. DPCSSYS CR instance 0 fields.
4. DPCSTX instance 1 fields.
5. RDPCSTX instance 1 fields.

Within each block, comments name the register and the following `#define`s enumerate fields in that register. Instance 1 mostly repeats the instance 0 field layout with the prefix changed from `0` to `1`, allowing the same driver logic to target either physical transmitter instance by selecting the matching macro set.

## Dependencies

This file depends only on the C preprocessor and integer macro expressions. It is intended to be included by low-level AMDGPU display code together with the register offset header for the same ASIC register version.

The masks assume 32-bit register accesses, as shown by mask values such as `0xFFFFFFFFL`, `0x80000000L`, and packed multi-bit fields. Code that uses these macros depends on common register helper idioms such as read-modify-write, bitfield packing, and polling status bits after setting request bits.

## Integration Points

- Offset macros from `dpcs_3_0_3_offset.h` are the natural pair for these field macros. A caller writes or reads a concrete `mm...` register and uses this file's `__SHIFT`/`_MASK` constants to isolate the required field.
- Clock and reset integration uses fields such as `DPCS_SYMCLK_EN`, `RDPCS_TX_CLK_EN`, `RDPCS_SRAMCLK_EN`, `DPCS_TX_SOFT_RESET`, `RDPCS_TX_SOFT_RESET`, and PHY reset fields.
- Interrupt integration uses FIFO error, DPALT toggle, clear, and mask fields in `DPCSTX*_DPCSTX_INTERRUPT_CNTL` and `RDPCSTX*_RDPCSTX_INTERRUPT_CONTROL`.
- Link and PHY programming uses the lane-specific `PHY_CNTL3` through `PHY_CNTL6` groups, MPLLB fields in `PHY_CNTL7` through `PHY_CNTL14`, and fuse/load-value registers.
- DPALT ownership and firmware/driver coordination use `RDPCSTX*_RDPCSTX_DMCU_DPALT_*` and `RDPCSTX*_RDPCSTX_DPALT_CONTROL_REG` fields, including `ALLOW_DRIVER_ACCESS` and `DRIVER_ACCESS_BLOCKED`.

## Risks

- The file provides raw hardware bit positions with no type safety. Using a field macro with the wrong register, wrong instance, or wrong offset will compile and can corrupt unrelated bits.
- Status, clear, request, and mask fields share similar names. For example, fields ending in `_MASK` can mean a hardware interrupt mask field, while the macro suffix `_MASK` also denotes the bit mask constant; this makes careful naming review important.
- Several fields represent handshakes, such as request/ack, clock-on status, power-stable status, DPALT disable/ack, and PLL update pending. Driver code must preserve the required sequencing and polling semantics outside this header.
- `DPCSTX0_DPCSTX_DEBUG_CONFIG` has shift/mask macros in this file, but the listed offset header does not define a matching `mmDPCSTX0_DPCSTX_DEBUG_CONFIG` address. Consumers need an address from another valid source or should avoid using that field.
- The instance-0 and instance-1 blocks are intentionally duplicated and mostly symmetric. Manual edits or hand-written users can easily mix prefixes, especially across per-lane fields that already contain `TX0` through `TX3` lane numbering.
- Full-width fields such as scratch/spare/PLL update data use `0xFFFFFFFFL`; callers must avoid unintended read-modify-write assumptions for registers where the whole word is payload.

## Test/Build Signals

- Basic build coverage confirms include-guard syntax and any referenced macro spellings, but unreferenced fields receive no compile-time validation.
- Functional validation is hardware-facing: display link bring-up, DisplayPort/HDMI mode setting, link training, interrupt handling, hotplug, low-power entry/exit, and DPALT ownership transitions.
- Static validation can check that masks match shifts, that instance 1 mirrors instance 0 where expected, and that register sections align with the offset header. The header itself does not encode those invariants as assertions.
