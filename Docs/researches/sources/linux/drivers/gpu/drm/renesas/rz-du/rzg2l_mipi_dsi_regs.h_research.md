# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi_regs.h

## Purpose
This header defines the RZ/G2L and RZ/V2H MIPI DSI DPHY and link register map used by the DSI host/bridge driver.

## Important APIs and Data Structures
There are no functions or structs. Macro groups cover base RZ/G2L DPHY control/timing registers, RZ/V2H PLL and PHY timing registers, link status, lane setup, HS clock setup, DSI RX result slots, clock-lane stop timing, video input channel timing, and sequence channel descriptors.

## Control Flow
The file has no executable logic. The DSI driver uses these macros to compose MMIO writes for DPHY initialization, link startup, video timing, command descriptor submission, response parsing, and shutdown.

## Dependencies
It includes `<linux/bits.h>` for bit and mask helpers. The implementation also uses bitfield helpers with these masks.

## Integration Points
`rzg2l_mipi_dsi.c` uses the DPHY macros for both original RZ/G2L and RZ/V2H paths, and uses link macros to drive the common video and sequence-channel portions.

## Risks
The same driver applies different `phy_reg_offset` and `link_reg_offset` values by hardware info, so the register offsets here are relative to different base windows. Field width mistakes would corrupt PLL, timing, or descriptor programming and likely appear as PHY lock or transfer timeouts.

## Test and Build Signals
Compile coverage is through the RZ/G2L MIPI DSI object. Runtime signals include successful lane capability reads, timing register writes, HS clock status transitions, video channel ready/stop polling, and descriptor completion.
