# Research: sources/linux/drivers/media/platform/ti/omap3isp/ispreg.h

## Purpose

`ispreg.h` is the register map and bitfield definition header for the OMAP3 ISP driver. For this work item it supplies the hardware constants consumed by CCP2, CSI-2, CSI PHY, H3A AF/AEWB, histogram, and preview modules. It does not implement behavior, but nearly every register access in the listed `.c` files depends on its offsets, masks, shifts, and helper macros.

## Important APIs/Data Structures

- Top-level ISP offsets cover revision, sysconfig/status, IRQ enable/status, control, secure, and timing-control registers.
- SBL definitions include shared bus/request controls used by CSI2, CCP2, and preview memory paths.
- Preview definitions include `ISPPRV_*` register offsets, PCR feature bits, table addresses, coefficient/matrix fields, crop/size fields, and SDR address/offset registers.
- H3A definitions include AEWB and AF buffer, window, paxel, coefficient, and PCR fields.
- Histogram definitions include PCR, CNT, WB gain, region, address, and data registers.
- CCP2 definitions include SYSCONFIG/SYSSTATUS, LCx IRQ/control/data registers, LCM memory-channel registers, and CTRL fields.
- CSI-2 definitions include controller status/control/IRQ registers, PHY config and IRQ fields, timing fields, context registers, and transcode registers.
- CSIPHY and SCM/control definitions include PHY timing registers and OMAP3430/3630 camera routing fields.

## Control Flow

The header contributes to control flow indirectly: drivers read status bits to decide reset completion, busy state, stop synchronization, and interrupt causes; write control bits to enable modules, subpaths, features, and power states; and compose register values with masks/shifts for media formats, window geometry, lane routing, and buffer offsets.

## Dependencies

`ispreg.h` is consumed by `ispccp2.c`, `ispcsi2.c`, `ispcsiphy.c`, `isphist.c`, and `isppreview.c` in this subset. It relies on common kernel bit helpers such as `BIT()` being available through include chains. It is tightly coupled to `isp.h` register access helpers that take memory-resource IDs and offsets from this header.

## Integration Points

This header is the hardware contract between the software modules and the OMAP3 ISP register layout. CCP2 uses `ISPCCP2_*`; CSI-2 and CSI PHY use `ISPCSI2_*` and `ISPCSIPHY_*`; preview uses `ISPPRV_*` plus SBL fields; H3A and histogram stats use `ISPH3A_*` and `ISPHIST_*`; `ispcsiphy.c` also uses OMAP3430/3630 camera PHY control bits with `regmap`.

## Risks

Incorrect masks or shifts here cause silent hardware misprogramming across multiple modules. Some bitfield names have revision-specific meanings, especially CCP2 video-port divisors and OMAP3630 CSI PHY routing. Macro families that take indexes, such as CSI-2 context and lane-position macros, require callers to pass hardware-valid ranges. Because this header has no type safety, mixing status and enable bits from similarly named registers is easy.

## Test/Build Signals

Build signals include successful compilation of all listed modules against these macros. Runtime signals are hardware-facing: reset-done polling succeeds, interrupts clear and mask correctly, media-format IDs produce expected CSI2/CCP2 data, preview tables load at the right addresses, H3A/HIST buffers fill, SBL paths enable without overflows, and PHY lane/routing configuration matches the connected sensor.
