# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_ethtool.h

## Purpose
`ionic_ethtool.h` exposes the single netdev hook used to attach Ionic ethtool operations.

## Important APIs/Data Structures
The header declares `void ionic_ethtool_set_ops(struct net_device *netdev);`. The concrete `struct ethtool_ops` remains private to `ionic_ethtool.c`.

## Control Flow
Netdev setup code calls `ionic_ethtool_set_ops()` after allocating/configuring a netdev. The function assigns the file-local `ionic_ethtool_ops` table to `netdev->ethtool_ops`, enabling ethtool callbacks for that interface.

## Dependencies
The declaration references `struct net_device`, provided by including contexts through networking headers. The implementation depends on the larger Ionic LIF, device, stats, and firmware-command infrastructure.

## Integration Points
`ionic_lif.c` is the expected caller during netdev initialization. All user-facing ethtool operations for Ionic become reachable through this one assignment.

## Risks
Because the ops table is private, any consumer needing ethtool support must remember to call this setup function. Calling it before the netdev private LIF state is initialized would make callbacks dereference incomplete state.

## Test/Build Signals
Build signals are a resolved `ionic_ethtool_set_ops()` reference from LIF setup. Runtime signals include `ethtool` commands dispatching to Ionic-specific callbacks rather than generic defaults.
