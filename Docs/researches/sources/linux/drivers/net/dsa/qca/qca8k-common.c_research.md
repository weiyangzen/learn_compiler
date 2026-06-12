# Research: sources/linux/drivers/net/dsa/qca/qca8k-common.c

## Purpose
This file provides the shared QCA8K DSA behavior used by the chip-specific driver: register wrappers, MIB description and reading, FDB/VTU table operations, bridge membership, STP state, VLANs, MDBs, mirroring, MTU, ageing, EEE, and LAG offload.

## Important APIs/Data Structures
- `ar8327_mib[]` describes ethtool counter names, offsets, and widths.
- `qca8k_read()`, `qca8k_write()`, and `qca8k_rmw()` wrap regmap access.
- `qca8k_readable_table` constrains regmap readable ranges.
- `struct qca8k_fdb` represents ATU/FDB table entries read from and written to hardware.
- Public DSA helpers include `qca8k_port_fdb_add()`, `qca8k_port_vlan_add()`, `qca8k_port_bridge_join()`, `qca8k_port_mirror_add()`, and `qca8k_port_lag_join()`.

## Control Flow
FDB and VLAN operations serialize table access with `priv->reg_mutex`, write staging registers, issue a command, and poll busy bits. DSA bridge callbacks update per-port lookup-member masks, respecting isolated ports. STP state updates program hardware state and learning bits. VLAN add/delete updates VTU entries and PVID/default egress state. Etthool stats either use the Ethernet MIB autocast path if available or fall back to direct register reads. LAG join validates DSA LAG constraints, programs a global hash mode, and refreshes trunk membership tables.

## Dependencies
- Register definitions and state types from `qca8k.h`.
- DSA bridge, VLAN, MDB, LAG, and switchdev callback data structures.
- Kernel regmap, netdevice, if_bridge, ethtool, and mutex APIs.
- Optional management-autocast support supplied by `qca8k-8xxx.c` through `priv->info->ops`.

## Integration Points
- `qca8k-8xxx.c` installs these functions in `qca8k_switch_ops`.
- The DSA core calls these callbacks for bridge, VLAN, FDB, MDB, mirror, MTU, EEE, and LAG operations.
- The internal hardware tables integrate Linux bridge state with switch ATU/VTU and lookup-member registers.
- Etthool reads expose the `ar8327_mib[]` counter set to userspace.

## Risks
- ATU and VTU accesses are command/register-window based; missing `reg_mutex` coverage can interleave table commands.
- VLAN 0 and default VID handling are special and affect untagged forwarding behavior.
- LAG hash mode is global, so multiple LAGs with mismatched hash settings cannot all be offloaded.
- Mirror support allows one monitor port, and state tracking must remain consistent across ingress and egress deletion.
- MTU changes require temporarily disabling CPU ports to avoid switch instability.

## Test/Build Signals
- Build signal: compiled into the composite QCA8K object through `qca8k-y`.
- Functional signal: Linux bridge joins/leaves should update port isolation and member masks.
- Functional signal: `bridge vlan`, FDB add/delete/dump, multicast database updates, mirroring, LAG joins, and ethtool stats should exercise distinct callbacks.
- Runtime signal: FDB/VTU busy polling should complete without `-ETIMEDOUT` under normal hardware operation.
