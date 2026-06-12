# Research: sources/linux/drivers/media/platform/ti/omap3isp/isph3a.h

## Purpose

`isph3a.h` centralizes H3A autofocus (AF) and auto-exposure/auto-white-balance (AEWB) register bit definitions plus lifecycle prototypes. It is shared by `isph3a_aewb.c` and `isph3a_af.c` to program the H3A hardware block through the common `ispstat` framework.

## Important APIs/Data Structures

- AEWB constants include `AEWB_PACKET_SIZE`, `AEWB_SATURATION_LIMIT`, change-flag bits, and H3A PCR bits for AEW enable, A-law, busy status, and mask fields.
- AF constants include PCR fields (`AF_FVMODE`, `AF_RGBPOS`, `AF_MED_TH`, `AF_MED_EN`, `AF_ALAW_EN`, `AF_EN`), paxel register masks, coefficient masks, and bit shifts.
- Public prototypes are `omap3isp_h3a_aewb_init()`, `omap3isp_h3a_af_init()`, `omap3isp_h3a_aewb_cleanup()`, and `omap3isp_h3a_af_cleanup()`.

## Control Flow

This header has no executable flow, but the constants directly shape AF/AEWB setup. The `.c` files validate userspace config against public limits from `<linux/omap3isp.h>`, compose register values with these shifts/masks, and use the init/cleanup functions to register H3A stat subdevices with `ispstat`.

## Dependencies

The header includes `<linux/omap3isp.h>` for userspace-facing H3A config structures and limits. It expects `struct isp_device` through the driver include chain. Register offsets such as `ISPH3A_AEWWIN1` and `ISPH3A_AFPAX1` are provided by `ispreg.h` in the implementation files, while this header provides bit-level helpers.

## Integration Points

`isph3a_aewb.c` uses AEWB packet sizing, PCR mask bits, and busy bits. `isph3a_af.c` uses AF PCR, paxel, start, coefficient, and shift definitions. The init prototypes are called by the ISP module bring-up path, and cleanup prototypes are used during teardown.

## Risks

`ISPH3A_PCR_AEW_MASK` references AEWB bitfields that must remain defined by the included UAPI header or register definitions; mismatch between UAPI names and hardware register names would break builds. AF and AEWB share the same H3A PCR register, so masks must avoid clobbering each other's enable/configuration bits. Any new H3A feature should be checked for overlap with these bit definitions.

## Test/Build Signals

Build signals are strongest for this header: both AF and AEWB modules must compile with the expected UAPI and register definitions. Runtime signals include AF and AEWB subdevice initialization, correct busy-bit polling, and no cross-disable between AF and AEWB when each module updates H3A PCR fields.
