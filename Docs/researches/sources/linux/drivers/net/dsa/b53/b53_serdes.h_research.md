# Research: sources/linux/drivers/net/dsa/b53/b53_serdes.h

## Purpose
This header defines non-standard B53 SerDes page/register constants, digital control/status bit masks, SerDes block IDs, the lane mapping inline helper, and exported SerDes function prototypes.

## Important APIs/data structures
Important constants include `B53_SERDES_PAGE`, `B53_SERDES_BLKADDR`, `B53_SERDES_LANE`, `B53_SERDES_ID0`, MII-register offset macros, digital control/status offsets, status bits for link/duplex/speed/pause/errors, and block IDs such as `SERDES_DIGITAL_BLK`, `SERDES_ID0`, `SERDES_MII_BLK`, and `SERDES_XGXSBLK0_BLOCKADDRESS`. `b53_serdes_map_lane` delegates lane mapping to `dev->ops->serdes_map_lane` and returns `B53_INVALID_LANE` when unavailable.

## Control flow
The header has one inline control path: map a B53 port to a SerDes lane only if the backend installed a lane mapper. It also conditionally declares or stubs `b53_serdes_init`; when `CONFIG_B53_SERDES` is disabled, calls compile to `-ENODEV`.

## Dependencies
It depends on PHY and type headers, `struct b53_device` from the including context, and `B53_INVALID_LANE` from the private header. The implementation resides in `b53_serdes.c`.

## Integration points
`b53_srab.c` includes this header to initialize SerDes ports, expose capabilities, select PCS instances, and control SerDes link state. `b53_common.c` reaches these functions indirectly through backend hooks in `struct b53_io_ops`.

## Risks
The header assumes includers have a complete `struct b53_device` definition with `ops`. Constants are hardware-specific; wrong bit interpretation would break PCS mode, link state, or pause reporting. The disabled-config stub means SRAB can compile without SerDes, but SGMII functionality will intentionally be unavailable.

## Test/build signals
Build signals include successful compilation with `CONFIG_B53_SERDES=y/m` and with it disabled. Runtime signals include valid lane mapping, SerDes initialization only on mapped SGMII ports, and phylink capability exposure matching the lane constants.
