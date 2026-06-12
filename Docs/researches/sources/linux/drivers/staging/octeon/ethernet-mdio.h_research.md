# Research: sources/linux/drivers/staging/octeon/ethernet-mdio.h

## Purpose
Declares the MDIO/PHY helper interface shared with the Octeon Ethernet core.

## Important APIs/Data Structures
Declares external `cvm_oct_ethtool_ops`, `cvm_oct_ioctl()`, and `cvm_oct_phy_setup_device()`.

## Control Flow
No runtime flow. Including C files assign the ethtool ops and call the PHY setup/ioctl helpers from netdev operations.

## Dependencies
Includes networking, Ethernet, IP, ethtool, proc/seq, optional XFRM, and destination-cache headers.

## Integration Points
Used by `ethernet.c`, `ethernet-rgmii.c`, `ethernet-sgmii.c`, and `ethernet-mdio.c` to share PHY functionality.

## Risks
The header includes more dependencies than its declarations require, increasing rebuild surface. Declaration drift would break netdev op wiring at compile time.

## Test/Build Signals
Objects including this header should resolve `cvm_oct_ethtool_ops`, `cvm_oct_ioctl`, and `cvm_oct_phy_setup_device` from `ethernet-mdio.o`.
