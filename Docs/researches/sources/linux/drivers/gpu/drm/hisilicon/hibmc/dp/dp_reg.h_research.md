# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_reg.h

## Purpose
- Defines the hibmc DP transmitter register map, bitfields, interrupt offsets, AUX registers, timing registers, and SerDes tuning constants.
- Acts as the private hardware contract for the DP AUX, hardware, link, and SerDes implementation files.

## Important APIs/Data Structures
- AUX register definitions cover command/address, write/read data, request control, status, timeout, byte count, and HPD state fields.
- Video and timing definitions cover stream control, active/blank sizes, sync widths, TU sizes, MSA registers, timing generator, timing sync, and colorbar registers.
- DPTX definitions cover reset, clock control, global lane control, interrupt enable/status, HDCP config, and DP global interrupt status/clear offsets.
- SerDes definitions cover host offset, lane-rate registers, lane status, PMA TX de-emphasis field, TX voltage/pre-emphasis constants, and bandwidth encodings.

## Control Flow
- This header has no executable flow; callers use the constants to compose register writes, poll status bits, and program the DP PHY/stream blocks.

## Dependencies
- Depends on kernel bitfield macros such as `BIT()` and `GENMASK()` being visible through including source files.
- Encodes assumptions shared with DRM DP constants such as link-rate encodings and training pattern behavior.

## Integration Points
- Included by all requested hibmc DP implementation files and by the main hibmc driver for DP interrupt/SerDes probing offsets.
- Register field names are consumed by `hibmc_dp_reg_write_field()` style helpers in the DP common layer.

## Risks
- Incorrect offset or mask values compile cleanly but directly misprogram display hardware.
- The SerDes TX table in `dp_serdes.c` relies on the specific numeric de-emphasis constants defined here.
- Mixed DP-core and SerDes offsets in one file require callers to use the right base pointer (`base` versus `serdes_base`).

## Test/Build Signals
- Compile success verifies symbol names, but meaningful validation requires DP mode setting, AUX transactions, HPD interrupts, and link-training on real hardware.
- Register trace/debug output around timing programming and SerDes status can indirectly validate these constants.
