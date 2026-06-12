# Research: sources/linux/include/linux/mlx5/fs.h

## Purpose
This header is the public mlx5 flow-steering interface. It defines flow namespaces, table types, destination types, rule specifications, flow action containers, table/group/rule lifecycle APIs, flow counters, modify-header and packet-reformat objects, match definers, and root namespace device redirection helpers.

## Important APIs/Data Structures
Flow destination types include vports, flow tables, TIRs, samplers, uplink, physical port, counters, flow table numbers, ranges, table type destinations, and VHCA RX. `enum mlx5_flow_namespace_type` enumerates NIC, FDB, eswitch ingress/egress, sniffer, egress, RDMA, IPsec, MACsec, transport, LAG, offload, ethtool, kernel, and leftovers namespaces. `enum fs_flow_table_type` maps namespaces to firmware table types such as NIC RX/TX, FDB, ACLs, sniffer, RDMA, port select, and transport.

`struct mlx5_flow_spec` contains match criteria enable bits, firmware-format match criteria and values, and `struct mlx5_flow_context` flags, tag, and source. `struct mlx5_flow_destination` is a tagged union for the possible destination payloads. `struct mlx5_flow_table_attr` describes flow table priority, size, level, flags, UID, vport ownership, next-table link, and autogroup reservation settings.

Rule construction uses `struct mlx5_flow_act`, which holds the firmware action bitmask, optional modify-header and packet-reformat objects, crypto parameters, action flags, up to two VLAN entries, optional IB counters, explicit flow group, and executable ASO data. Lifecycle APIs include namespace lookup, table creation/destruction, group creation/destruction, rule add/delete/modify, flow counter create/query/destroy, modify-header alloc/dealloc, match-definer create/destroy/id lookup, packet-reformat alloc/dealloc, flow-table ID lookup, root namespace lookup, and root device reassignment.

## Control Flow
Typical flow setup starts by locating a namespace with `mlx5_get_flow_namespace()`, `mlx5_get_fdb_sub_ns()`, or `mlx5_get_flow_vport_namespace()`. A caller fills `struct mlx5_flow_table_attr`, creates a regular, auto-grouped, vport, or LAG demux table, creates explicit groups when needed, fills a match spec, action, and destinations, then calls `mlx5_add_flow_rules()`. Teardown reverses the order by deleting rules, destroying groups, deallocating action-side objects, and destroying the table.

Counter flow creates a counter, attaches it as a destination or action-side resource, queries cached/raw/live statistics, and destroys or refcounts local counters. Header-modification and packet-reformat flows allocate firmware objects first, reference them from `struct mlx5_flow_act` or vport destinations, and deallocate after rule removal. `build_leftovers_ft_param()` supplies the fixed priority, entry count, and group count for leftovers tables.

## Dependencies
This header depends on `linux/mlx5/driver.h` and `linux/mlx5/mlx5_ifc.h` for core device handles, firmware command layouts, match-parameter sizes, action constants, and capability-format macros. It also references RDMA `struct ib_counters`, `struct mlx5_fc`, firmware ASO concepts, mutexes, hash tables, VLAN fields, and flow steering opaque types.

## Integration Points
Eswitch, LAG, MACsec, IPsec, RDMA, Ethernet, sniffer, ethtool, and bridge offload code use this header to create steering tables and rules in their assigned namespaces. `driver.h` stores flow steering, flow counter stats, RoCE allow rules, and flow-table pool pointers that are manipulated through this API. `lag.h` uses `struct mlx5_flow_table_attr` for demux initialization, while `eswitch.h` returns `struct mlx5_flow_handle` from send-to-vport rule creation.

## Risks
Flow steering is firmware-contract-heavy: match arrays must use the exact `fte_match_param` layout and destination unions must match their type tags. Namespace and table type selection determines where packets are intercepted; choosing the wrong namespace can bypass security or offload rules. Action object lifetimes are external to rules, so deleting or deallocating modify-header, packet-reformat, counter, or ASO objects too early can leave invalid firmware references. Table flags such as unmanaged, other-vport, uplink-vport, and other-eswitch alter ownership assumptions and need capability-aware use.

## Test/Build Signals
Build signals include compiling users across NIC, FDB, RDMA, MACsec, IPsec, LAG, and eswitch namespaces with all opaque types declared. Runtime signals include successful table/group/rule creation and teardown, expected packet matches in each namespace, accurate flow counter queries, valid flow-table IDs, correct modify-header and packet-reformat behavior, and clean failure handling when firmware rejects unsupported table flags or actions.
