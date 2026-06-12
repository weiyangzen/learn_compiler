# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_mdio.h

## Purpose
Declares HIBMCGE MDIO/PHY lifecycle and NP link repair functions.

## Important APIs/Data Structures
Exports `hbg_mdio_init`, `hbg_phy_start`, `hbg_phy_stop`, and `hbg_fix_np_link_fail`.

## Control Flow
No executable flow. The header separates probe-time MDIO initialization, netdev open/stop PHY control, and service-work link repair.

## Dependencies
Requires `struct hbg_priv` from common driver headers.

## Integration Points
Included by `hbg_main.c` and implemented by `hbg_mdio.c`.

## Risks
Signature drift affects probe, open/stop, and service repair paths.

## Test/Build Signals
HIBMCGE build success and PHY start/stop behavior during netdev open/close are the main signals.
