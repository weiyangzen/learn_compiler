# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_ethtool.h

## Purpose
This header declares the BNGE ethtool setup hook used by netdevice initialization code.

## Important APIs/Data Structures
- `bnge_set_ethtool_ops(struct net_device *dev)` assigns the BNGE ethtool operations table to a netdevice.

## Control Flow
There is no standalone runtime flow. BNGE netdevice setup calls this function after allocating or initializing the netdevice so ethtool requests route to BNGE callbacks.

## Dependencies
- References `struct net_device`, supplied by includers.
- Implemented by `bnge_ethtool.c`.

## Integration Points
- Connects BNGE netdevice setup code with the ethtool implementation file.
- Makes ethtool support available without exposing the static operations table outside `bnge_ethtool.c`.

## Risks
- If netdevice setup does not call this hook, users lose BNGE ethtool stats, link settings, pause settings, and driver info.
- The header intentionally exposes only the installer, so future ethtool helpers need explicit declarations if shared elsewhere.

## Test/Build Signals
- Compile-time coverage comes from the BNGE netdevice module including this header.
- Runtime validation includes ethtool commands successfully dispatching to BNGE after netdevice registration.
