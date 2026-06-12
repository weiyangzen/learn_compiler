# Research: sources/linux/drivers/infiniband/core/cma_configfs.c

## Purpose

`cma_configfs.c` provides the RDMA CM configfs interface under an `rdma_cm` subsystem. It lets users create a configfs group for a named RDMA device and inspect or change per-port CMA defaults for RoCE mode and RoCE TOS.

## Important APIs/Data Structures

- `struct cma_dev_group` represents a configfs device group, holding the device name, a top-level device group, a `ports` group, and an array of per-port groups.
- `struct cma_dev_port_group` represents one port directory and stores `port_num`, a parent `cma_dev_group`, and its config group.
- `default_roce_mode_show/store` expose the per-port default GID type using `ib_cache_gid_type_str`, `ib_cache_gid_parse_type_str`, `cma_get_default_gid_type`, and `cma_set_default_gid_type`.
- `default_roce_tos_show/store` expose the per-port default RoCE TOS using `cma_get_default_roce_tos`, `cma_set_default_roce_tos`, and `kstrtou8`.
- `make_cma_dev` and `drop_cma_dev` are configfs group operations for creating and removing per-device groups.
- `cma_configfs_init` and `cma_configfs_exit` register and unregister the `rdma_cm` configfs subsystem.

## Control Flow

When a user creates a device group, `make_cma_dev` looks up a live `cma_device` by matching `dev_name(&ib_dev->dev)` against the requested name. It allocates `cma_dev_group`, records the name, initializes the `ports` group, creates one default port group per physical port via `make_cma_ports`, then returns the initialized device config group.

Attribute operations convert a configfs item back to `cma_dev_port_group`, reacquire the current `cma_device` by name, perform the requested get or set for that port, and release the CMA device reference. The lookup-on-access design avoids holding stale device pointers inside configfs items.

When the user removes a device group, `drop_cma_dev` removes default groups and drops the config item reference. Release callbacks free the per-port array and then the device group object when configfs lifetime rules allow it.

Subsystem initialization creates the root config group, initializes its mutex, and registers it with configfs. Exit unregisters the subsystem and destroys the mutex.

## Dependencies

- Kernel configfs APIs for subsystem, group, item, attribute, and release management.
- RDMA core CMA helpers declared in `cma_priv.h` for device enumeration, refcounting, and per-port defaults.
- GID string conversion helpers declared in `core_priv.h`.
- RDMA device metadata from `rdma/ib_verbs.h` and `rdma/rdma_cm.h`.

## Integration Points

- Called from `cma.c` module init and cleanup through `cma_configfs_init` and `cma_configfs_exit`, depending on the `CONFIG_INFINIBAND_ADDR_TRANS_CONFIGFS` gate in `cma_priv.h`.
- Uses `cma_enum_devices_by_ibdev` to safely find live CMA devices and `cma_dev_put` to release references.
- Mutates the arrays that `cma.c` consults during RoCE GID type selection and route TOS selection.
- Presents per-device directories with a `ports/<port>/default_roce_mode` and `ports/<port>/default_roce_tos` shape.

## Risks

- Configfs entries store the device name, not a persistent device pointer; rename or removal between group creation and attribute access makes operations return `-ENODEV`.
- `make_cma_ports` numbers ports as `i + 1`; this assumes the visible configfs port numbering matches the indexing used by `cma_get_ib_dev` and the CMA defaults.
- Attribute stores must validate both user input and device support. Unsupported GID types are rejected by `cma_set_default_gid_type`.
- Lifetime is split between configfs item references and transient CMA device references, so release callbacks must only free configfs-owned allocations.

## Test/Build Signals

- Build requires configfs support and the CMA configfs Kconfig option.
- Compile checks cover configfs callback signatures and access to CMA helper declarations.
- Runtime validation should create and remove an `rdma_cm/<device>` group, inspect generated port directories, read both attributes, write supported and unsupported RoCE mode strings, write valid and invalid TOS values, and remove the group while the underlying device is present or absent.
