# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/port.c

## Purpose

`port.c` manages mlx4 per-port Ethernet and InfiniBand configuration. It owns cached MAC, VLAN, and RoCE GID tables; implements port SET commands; handles bonding duplication of MAC/VLAN tables; maps RoCE GIDs to slaves; and reads cable module EEPROM data through MAD IFC commands.

## Important APIs and Data Structures

- `struct mlx4_mac_table`, `struct mlx4_vlan_table`, and `struct mlx4_roce_gid_table`: per-port caches with mutexes, entries, reference counts, and duplicate flags.
- MAC APIs: `mlx4_init_mac_table`, `mlx4_register_mac`, `__mlx4_register_mac`, `mlx4_unregister_mac`, `__mlx4_unregister_mac`, `__mlx4_replace_mac`, and `mlx4_get_base_qpn`.
- VLAN APIs: `mlx4_init_vlan_table`, `mlx4_find_cached_vlan`, `mlx4_register_vlan`, `__mlx4_register_vlan`, `mlx4_unregister_vlan`, and `__mlx4_unregister_vlan`.
- Bonding APIs: `mlx4_bond_mac_table`, `mlx4_unbond_mac_table`, `mlx4_bond_vlan_table`, and `mlx4_unbond_vlan_table`.
- RoCE GID APIs: `mlx4_init_roce_gid_table`, `mlx4_get_slave_num_gids`, `mlx4_get_base_gid_ix`, `mlx4_reset_roce_gids`, `mlx4_get_slave_from_roce_gid`, and `mlx4_get_roce_gid_from_slave`.
- SET_PORT APIs: `mlx4_SET_PORT`, `mlx4_SET_PORT_general`, `mlx4_SET_PORT_qpn_calc`, `mlx4_SET_PORT_user_mtu`, `mlx4_SET_PORT_user_mac`, `mlx4_SET_PORT_fcs_check`, `mlx4_SET_PORT_VXLAN`, `mlx4_SET_PORT_BEACON`, and `mlx4_SET_PORT_wrapper`.
- Module information API: `mlx4_get_module_info`, with helper formats `struct mlx4_mad_ifc` and `struct mlx4_cable_info`.

## Control Flow

Table initialization clears entries, references, and duplicate flags, then sets maximum usable counts from device capabilities. MAC and VLAN registration first lock the relevant table, optionally lock the peer table for multifunction bonding, search for existing entries to increment references, find a free compatible slot, update the cached table, and push the full table to firmware with `MLX4_CMD_SET_PORT`. Unregistration decrements references and only clears firmware entries when no local or duplicate reference remains.

For multifunction devices, public MAC/VLAN registration uses wrapped resource commands (`RES_MAC` and `RES_VLAN`) instead of direct table mutation. MAC registration also supports an old command format fallback for slaves by setting `MLX4_FLAG_OLD_REG_MAC` after an `-EINVAL` retry path succeeds.

Bond and unbond operations lock both port tables, verify compatible mirror state, mark duplicate slots, and update firmware tables for the ports that changed. The code treats duplicates as firmware-visible mirrored entries with zero references on the duplicate side.

RoCE GID partitioning reserves PF entries and divides remaining GIDs among VFs active on a port. `mlx4_common_set_port` validates slave GID updates for duplicates, merges them into the master cached GID table, copies the full table back into the mailbox, and issues SET_PORT. Reset logic zeroes the GID range assigned to a slave across its active Ethernet ports.

SET_PORT handling separates Ethernet and IB behavior. Ethernet operations rewrite QPN calculation fields, aggregate MTU/user MTU across slaves, restrict global pause changes to the master, and pass supported requests to firmware. IB operations aggregate slave capability masks, deny disallowed SM/device-management bits, optionally clear guest mailbox fields, and restore the previous capability mask on command failure.

Module EEPROM reads first query module ID, choose SFP or QSFP addressing/page rules, clamp read size to `MODULE_INFO_MAX_READ`, avoid crossing low-page boundaries, issue a MAD IFC module-info query, and translate MAD status errors into Linux-style return values.

## Dependencies

- Uses firmware command helpers and opcodes: `MLX4_CMD_SET_PORT`, `MLX4_CMD_MAD_IFC`, `MLX4_CMD_SET_MCAST_FLTR`, and `ALLOC_RES` wrappers for MAC/VLAN resources.
- Depends on mlx4 multifunction helpers such as `mlx4_is_mfunc`, `mlx4_is_slave`, `mlx4_is_master`, `mlx4_master_func_num`, `mlx4_get_active_ports`, `mlx4_phys_to_slaves_pport`, and `mlx4_slave_convert_port`.
- Uses capability fields for MAC/VLAN table sizes, port type, MTU limits, steering mode, RoCE support, traffic classes, and reserved QP bases.
- Uses mailbox allocation/free helpers for command payloads.
- Uses Linux Ethernet/VLAN constants and endian helpers for firmware table formats.

## Integration Points

- Ethernet netdev paths rely on MAC/VLAN registration, QPN calculation, user MTU/MAC, FCS, VXLAN, multicast filtering, and traffic-class queries.
- RDMA RoCE paths use GID table management and slave-to-GID mapping.
- QP allocation/profile code provides `reserved_qps_base` and `log_num_macs`, which `mlx4_get_base_qpn` uses to map MAC slots to QPN ranges.
- SR-IOV master command wrappers call `mlx4_SET_PORT_wrapper` to validate and translate slave SET_PORT requests.
- Cable/module information is exposed to higher-level ethtool or diagnostics code through `mlx4_get_module_info`.

## Risks

- MAC/VLAN bonding logic is sensitive to matching indices across two tables; mismatches cause high-availability duplication to be disabled or fail.
- Duplicate accounting is complex: duplicate entries have firmware table presence but may have zero references, so total/ref updates must remain consistent.
- `__mlx4_unregister_mac` decrements `table->total` in the duplicate path after changing the duplicate table; this area is easy to misread and should be tested in bonded cases.
- RoCE GID distribution divides by the number of VFs on a port; invalid active-port accounting could produce wrong ranges or division hazards.
- SET_PORT wrapper policy must prevent slaves from changing forbidden port state while still allowing MTU/user MTU/GID updates.
- Module EEPROM access depends on module IDs and page/address calculations; incorrect offset handling can request invalid cable pages.

## Test and Build Signals

- Build should include mlx4 Ethernet/RDMA code so table structures, command wrappers, and exported symbols resolve.
- MAC/VLAN tests should cover new registration, duplicate registration, replacement, unregister, table-full failures, and SR-IOV wrapped allocation paths.
- Bonding tests should cover bond/unbond with entries on one side, both sides, conflicting indices, and reference retention.
- RoCE tests should cover PF and VF GID range calculation, duplicate GID rejection, slave reset, and reverse GID-to-slave lookup.
- Port command tests should validate MTU aggregation across slaves, pause permission checks, IB capability aggregation, and VXLAN/FCS/user-MAC command paths.
- Module-info tests should read SFP and QSFP offsets near page boundaries and verify MAD error translation.
