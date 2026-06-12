# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_switchdev.h

## Purpose
This small header exposes the switchdev bridge-port lookup and STP-state query needed by other Spectrum modules while keeping the full bridge implementation private to `spectrum_switchdev.c`.

## Important APIs/Data Structures
It forward declares `struct mlxsw_sp_bridge` and `struct mlxsw_sp_bridge_port`. `mlxsw_sp_bridge_port_find()` looks up offloaded bridge-port state from a bridge context and netdevice. `mlxsw_sp_bridge_port_stp_state()` returns the cached bridge-port STP state as a `u8`.

## Control Flow
There is no executable control flow in the header. Callers pass a Spectrum bridge instance and bridge-port netdevice to obtain an opaque bridge-port handle, then query STP state if the lookup succeeds.

## Dependencies
The header includes `<linux/netdevice.h>` for `struct net_device`. It depends on the private switchdev implementation for the actual object layout and on kernel bridge/switchdev state being reflected in the cached `mlxsw_sp_bridge_port`.

## Integration Points
SPAN destination resolution uses this API to verify that a bridge egress candidate is in forwarding state before offloading remote mirroring. Other modules can avoid depending on the large switchdev implementation while still checking bridge-port state.

## Risks
Returned bridge-port pointers are opaque and tied to switchdev lifetime; callers need the same locking context expected by switchdev, typically RTNL, to avoid stale pointers. The API only exposes cached STP state, so it depends on switchdev attribute notifications being processed correctly.

## Test/Build Signals
Build coverage comes from modules including the header, especially SPAN. Runtime signals include correct mirror destination rejection for non-forwarding bridge ports and no stale-pointer warnings during bridge port removal.
