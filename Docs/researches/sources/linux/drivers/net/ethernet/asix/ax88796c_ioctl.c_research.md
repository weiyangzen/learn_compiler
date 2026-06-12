# Research: sources/linux/drivers/net/ethernet/asix/ax88796c_ioctl.c

## Purpose
This file implements AX88796C ethtool operations, private flags, MDIO register access through the SPI-attached MAC, and the netdev ioctl bridge to PHY MII ioctls.

## Important APIs/Data Structures
- `ax88796c_ethtool_ops` exposes driver info, link settings, pause parameters, register dumps, message level, and private flags.
- `ax88796c_mdio_read()` and `ax88796c_mdio_write()` implement `mii_bus` callbacks via AX88796C MDIO registers.
- `ax88796c_priv_flag_names` exposes the `SPICompression` ethtool private flag.
- `ax88796c_ioctl()` delegates to `phy_mii_ioctl()`.

## Control Flow
Ettool pause settings update `ax_local->flowctrl`; in autoneg mode they configure PHY advertised asym pause, otherwise they directly modify MAC pause bits under `spi_lock`. Register dumping iterates AX88796C register space while skipping masked registers, then appends PHY register reads. Private flag changes reject unknown bits and reject compression toggles while the netdev is running. MDIO reads/writes program `P2_MDIOCR`/`P2_MDIODR`, poll for valid completion, and serialize SPI access with `spi_lock`.

## Dependencies
This file depends on `ax88796c_main.h` for registers, flags, and device state, `ax88796c_ioctl.h` for declarations, Linux ethtool, PHYLIB, MII, bitmap, netdevice, and `read_poll_timeout()`.

## Integration Points
`ax88796c_main.c` installs `ax88796c_ethtool_ops` on the netdev, installs the MDIO callbacks on the driver's `mii_bus`, and calls `ax88796c_ioctl()` from `ndo_eth_ioctl`. The register dump mask is initialized by module init in `ax88796c_main.c`.

## Risks
MDIO polling uses SPI register reads and returns the polling error directly on timeout; PHY attach and ethtool operations depend on reliable serialized SPI access. Compression cannot be toggled while running, so user space must down the interface first. Register dump correctness depends on `ax88796c_no_regs_mask` matching inaccessible hardware registers.

## Test/Build Signals
Build signals are successful linkage with `ax88796c_main.o` and `ax88796c_spi.o`. Runtime checks include `ethtool -i`, `ethtool --show-priv-flags`, `ethtool -d`, pause parameter changes, and PHY MII reads through ioctl or ethtool link settings.
