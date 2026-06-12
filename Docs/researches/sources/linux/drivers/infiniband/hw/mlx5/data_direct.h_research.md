# Research: sources/linux/drivers/infiniband/hw/mlx5/data_direct.h

## Purpose
This header declares the small Data Direct interface used by the mlx5 IB driver to discover and bind an auxiliary PCI Data Direct device to an IB device by VUID. It is the public contract for `data_direct.c` and hides the global registration logic from other mlx5 IB code.

## Important APIs/Data Structures
- `struct mlx5_data_direct_dev` stores the backing `struct device`, PCI device, VUID string, and list node used by the global Data Direct device list.
- `mlx5_data_direct_ib_reg()` and `mlx5_data_direct_ib_unreg()` register or unregister an IB device's VUID interest.
- `mlx5_data_direct_driver_register()` and `mlx5_data_direct_driver_unregister()` expose PCI driver lifetime hooks.
- The file forward-declares `struct mlx5_ib_dev`, keeping the header light.

## Control Flow
This header has no executable control flow. Consumers include it to pass VUID registration requests into `data_direct.c`, which then performs binding when a matching `mlx5_data_direct_dev` is present.

## Dependencies
The structure relies on Linux kernel types `struct device`, `struct pci_dev`, and `struct list_head`, which must be available through including compilation units. The implementation depends on mlx5 IB internals for actual bind and unbind operations.

## Integration Points
The header integrates the IB driver with the Data Direct PCI subdriver. Other mlx5 IB code can call the registration functions during device bring-up or teardown without needing to understand the PCI VPD lookup and global list matching.

## Risks
The header exposes a raw `char *vuid` contract for registration, so callers must provide a valid NUL-terminated VUID matching the implementation's fixed-size copy assumptions. Because the structure includes a `list_head`, objects must only be linked under the implementation's locking discipline.

## Test/Build Signals
Useful build signals are successful compilation of modules including this header and no unresolved references to the four exported functions. Runtime validation requires probing a supported Data Direct PCI device and confirming a matching IB device binds and unbinds without stale list entries.
