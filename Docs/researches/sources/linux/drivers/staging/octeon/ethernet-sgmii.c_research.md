# Research: sources/linux/drivers/staging/octeon/ethernet-sgmii.c

## Purpose
Provides SGMII-specific init/open wrappers for the Octeon Ethernet common path.

## Important APIs/Data Structures
Exports `cvm_oct_sgmii_init()` and `cvm_oct_sgmii_open()`.

## Control Flow
Initialization delegates to `cvm_oct_common_init()` and leaves a FIXME for autonegotiation logic. Open delegates to `cvm_oct_common_open()` with generic `cvm_oct_link_poll()`.

## Dependencies
Depends on common Octeon netdev initialization, MDIO/PHY setup, and link polling helpers.

## Integration Points
`ethernet.c` assigns these functions as netdev ops for `CVMX_HELPER_INTERFACE_MODE_SGMII` ports and sets `priv->phy_mode` to `PHY_INTERFACE_MODE_SGMII`.

## Risks
Autonegotiation handling is explicitly incomplete. Any SGMII-specific hardware setup not covered by common helpers is absent.

## Test/Build Signals
SGMII ports should register as `eth%d`, initialize through the common path, connect to PHY/fixed-link descriptions, and report link changes through the generic poller.
