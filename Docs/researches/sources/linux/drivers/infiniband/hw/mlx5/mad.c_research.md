# Research: sources/linux/drivers/infiniband/hw/mlx5/mad.c

## Purpose

`mad.c` implements mlx5 RDMA MAD handling and MAD_IFC-based queries. It processes subnet, performance management, vendor, and congestion management MADs, provides a vport-counter PMA path for RoCE and SMI devices, and exposes helper queries for node, port, P_Key, GID, vendor, and extended port information.

## Important APIs and Data Structures

- `mlx5_ib_process_mad()` is the RDMA core MAD entry point.
- `mlx5_MAD_IFC()` wraps `mlx5_cmd_mad_ifc()` with SMI capability checks and M_Key/B_Key ignore modifier handling.
- `process_pma_cmd()` handles selected performance management MADs using vport counters or PPCNT registers.
- `mlx5_query_ext_port_caps()` queries extended port capability support.
- `mlx5_query_mad_ifc_*()` helpers fetch system image GUID, max P_Keys, vendor ID, node description, node GUID, P_Key table entries, GIDs, and port attributes.
- PMA helpers assign counter data into `ib_pma_portcounters` and `ib_pma_portcounters_ext`.

## Control Flow

`mlx5_ib_process_mad()` first filters unsupported methods and management classes. Subnet MADs are limited to GET, SET, and TRAP_REPRESS and skip SMInfo. Performance-management GETs use `process_pma_cmd()` when vport counters are supported; otherwise supported classes fall through to firmware MAD_IFC handling. Trap repress responses are consumed without a reply, while directed-route responses have the return bit set.

`process_pma_cmd()` resolves the native mlx5 core device for the RDMA port, with fallback to the first port if affiliation is absent. It reports PMA class capability for `IB_PMA_CLASS_PORT_INFO`, reads extended counters for `IB_PMA_PORT_COUNTERS_EXT`, and otherwise reads base counters. SMI devices query PPCNT with a plane index; other devices use vport counters for extended traffic counters and PPCNT for base counters.

The query helpers allocate input and output SMP buffers, initialize query MADs, call `mlx5_MAD_IFC()` with key checks ignored, and copy specific byte offsets into RDMA core structures.

## Dependencies

The file includes RDMA MAD, SMI, and PMA headers plus `mlx5_ib.h` and `cmd.h`. It depends on `mlx5_cmd_mad_ifc()`, `mlx5_core_access_reg()`, `mlx5_core_query_vport_counter()`, `mlx5_ib_get_native_port_mdev()`, `mlx5_ib_put_native_port_mdev()`, and device capability fields stored in `struct mlx5_ib_dev`.

## Integration Points

`main.c` installs `mlx5_ib_process_mad()` in `ib_device_ops`. It also calls the MAD_IFC query helpers when the active vport access method requires MADs, especially on non-virtualized IB ports. `mlx5_query_ext_port_caps()` fills `dev->port_caps[].ext_port_cap`, which later affects speed interpretation in `mlx5_query_mad_ifc_port()`.

## Risks

MAD payload parsing uses fixed byte offsets from IB specifications; incorrect offsets or endian handling would corrupt reported attributes. `can_do_mad_ifc()` blocks subnet MAD_IFC calls when a port lacks SMI capability, so capability initialization in `main.c` must run before these paths are exposed. Native-port fallback in PMA queries can hide unaffiliated multiport state by returning first-port data. Counter selection differs for SMI and non-SMI devices, so regressions can be link-layer specific.

## Test and Build Signals

Build signals include successful compilation with `cmd.h` MAD_IFC declarations and RDMA MAD structures. Runtime tests should issue supported and unsupported MAD classes/methods, query base and extended PMA counters, validate directed-route status handling, query P_Key/GID/port/node attributes, and verify SMI-denied subnet MADs return `-EPERM` through the failure path. Multiport and SMI-plane devices need separate coverage for native-port resolution.
