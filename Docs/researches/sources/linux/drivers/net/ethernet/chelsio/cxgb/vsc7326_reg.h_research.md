# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/vsc7326_reg.h

## Purpose

`vsc7326_reg.h` defines the register address macros and statistics indexes for the Vitesse VSC7321/VSC7326 MAC used by the T1/T2 `cxgb` driver. It is the symbolic hardware map consumed by `vsc7326.c`.

## Important APIs/data structures

`CRA(blk, sub, adr)` is the central address-construction macro. Register definitions cover system/CPU communication, BIST, FIFO, traffic shaper, SPI4, 10GbE MAC blocks, tri-speed MAC blocks, statistics, MIIM, and ingress frame-filter registers.

Important register families include `REG_SW_RESET`, `REG_MEM_BIST`, `REG_LOCAL_DATA`, `REG_LOCAL_STATUS`, FIFO watermark registers such as `REG_HIGH_LOW_WM`, SPI4 setup registers, per-port MAC registers such as `REG_MODE_CFG`, `REG_PAUSE_CFG`, `REG_MAX_LEN`, `REG_MAC_HIGH_ADDR`, `REG_MAC_LOW_ADDR`, and statistics helpers `REG_RX_OK_BYTES`, `REG_RX_BAD_BYTES`, and `REG_TX_OK_BYTES`.

The anonymous statistics enum assigns RMON counter indexes for RX and TX frame classes, errors, sizes, pause frames, collisions, underruns, and initialization.

## Control flow

This header has no executable control flow. It shapes the control flow in `vsc7326.c` by allowing loops over statistics indexes, per-port register address construction, full reset/BIST sequencing, FIFO setup, and MAC mode programming.

## Dependencies

The header is self-contained behind `_VSC7321_REG_H_`. It assumes consumers provide integer types and read/write routines. The comment notes not every defined register is necessarily used by the driver.

## Integration points

`vsc7326.c` uses this file for all VSC register programming, including global initialization tables, per-port setup tables, MAC address filtering, MTU, RX mode, speed/duplex/flow control, enable/disable, BIST, and RMON statistics.

## Risks

Register address construction depends on bit packing in `CRA`; a wrong block/subaddress value writes an unrelated hardware block. Some register macros accept port or FIFO numbers and do not validate range. The file mixes 10GbE and tri-speed definitions, so consumers must choose the correct port namespace. The statistics enum must stay aligned with hardware counter indexes or software stats will be mislabeled.

## Test/build signals

Build validation is inclusion by `vsc7326.c`. Runtime validation includes matching chip ID/status reads, successful reset/BIST, correct per-port register behavior, working MIIM if used, correct stats register reads, and no invalid TPI read/write diagnostics during MAC operations.
