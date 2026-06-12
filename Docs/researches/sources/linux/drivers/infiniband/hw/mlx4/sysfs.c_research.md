# Research: sources/linux/drivers/infiniband/hw/mlx4/sysfs.c

## Purpose
`sysfs.c` builds mlx4 master-device sysfs trees for SR-IOV InfiniBand management. It exposes per-port admin alias GUIDs, operational GIDs, physical PKeys, multicast group attributes, virtual-to-physical PKey mapping, and VF SMI control.

## Important APIs/Data Structures
- Device lifecycle entry points are `mlx4_ib_device_register_sysfs()` and `mlx4_ib_device_unregister_sysfs()`.
- Multicast sysfs extension helpers are `add_sysfs_port_mcg_attr()` and `del_sysfs_port_mcg_attr()`.
- `struct mlx4_ib_iov_sysfs_attr` instances back dynamic per-index admin GUID, GID, and PKey files under `iov/ports/<port>/`.
- `struct mlx4_port`, `struct port_attribute`, and `struct port_table_attribute` back per-slave PKey/GID mapping files under the PKey tree.
- Sysfs callbacks include admin GUID show/store, operational GID show, physical PKey show, virtual PKey show/store, and VF SMI enable/status show/store.

## Control Flow
Registration is master-only. It creates an `iov` root under the RDMA device kobject, a `ports` subtree, and for each RDMA port builds `admin_guids`, `gids`, `pkeys`, and `mcgs` directories. Admin GUID files are read/write and update the alias GUID records under `ag_work_lock` before scheduling alias GUID work. Operational GID and physical PKey files query provider helpers and emit current values.

The PKey tree is also master-only and creates one device subtree per slave/VF, then a `ports` subtree containing active ports. Each port creates `pkey_idx` and `gid_idx` attribute groups and, for non-Ethernet non-master ports, SMI admin/status files. PKey stores reject Dom0 remapping, parse either `no` or a physical PKey index, update the virtual-to-physical table, sync hardware, and generate a PKey event. Unregistration walks the dynamic kobjects and groups, removes optional SMI files, drops kobject references, and frees allocated attribute arrays.

## Dependencies
The file depends on Linux kobject/sysfs APIs, mlx4 SR-IOV and alias GUID management, mlx4 PKey synchronization and event generation, RDMA port/GID/PKey query helpers, PCI names, and provider-private `mlx4_ib_dev` SR-IOV state from `mlx4_ib.h`.

## Integration Points
The admin GUID tree integrates with alias GUID update work and `mlx4_set_admin_guid()`. The PKey tree integrates with mlx4 virtual-to-physical PKey tables and event generation used by VFs. `mcgs_parent` is exported through helper functions so multicast group code can add/remove attributes beneath a port's `mcgs` directory. VF SMI controls integrate with mlx4 core `mlx4_vf_*smi*` policy functions.

## Risks
Kobject ownership is delicate: creation uses repeated `kobject_get()` calls and teardown uses multiple matching `kobject_put()` calls. Any change to directory topology or error unwinding can leak references or free objects too early. Admin GUID stores use `sscanf()` and return `count` even for attempts to modify GUID 0 block 0, so caller-visible errors are limited. PKey remapping affects VF-visible partitioning and must not permit master/Dom0 remaps. The file is master-only; non-master behavior should remain a no-op.

## Test/Build Signals
Build signals include sysfs/kobject API compatibility and mlx4 SR-IOV helper availability. Runtime signals include `iov/ports/<n>/admin_guids`, `gids`, `pkeys`, and `mcgs` directories appearing only on master devices; admin GUID writes triggering alias GUID work; PKey map reads/writes for VFs; SMI files absent on Ethernet/master ports and present on eligible IB VF ports; clean unregister with no sysfs warnings; and correct behavior when intermediate directory or attribute creation fails.
