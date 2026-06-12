# Research: sources/linux/drivers/infiniband/hw/mlx5/data_direct.c

## Purpose
This file implements discovery and affiliation between mlx5 IB devices and ConnectX-8 Data Direct PCI devices. It reads a VUID from the Data Direct device VPD, tracks registered IB devices by VUID, and calls mlx5 IB bind/unbind hooks when both sides are present.

## Important APIs/Data Structures
- `mlx5_data_direct_ib_reg()` allocates a registration record for an `mlx5_ib_dev`, copies the VUID, binds immediately if a matching Data Direct device is already present, and records the registration.
- `mlx5_data_direct_ib_unreg()` removes one IB registration and warns if the IB device was never registered.
- `mlx5_data_direct_driver_register()` and `mlx5_data_direct_driver_unregister()` wrap `pci_register_driver()` and `pci_unregister_driver()`.
- `struct mlx5_data_direct_registration` stores an IB device pointer, copied VUID, and list node.
- `mlx5_data_direct_dev_list` and `mlx5_data_direct_reg_list` are protected by `mlx5_data_direct_mutex`.
- `mlx5_data_direct_pci_table` matches Mellanox PCI device `0x2100`.

## Control Flow
On PCI probe, the file allocates `mlx5_data_direct_dev`, enables the PCI device, configures DMA masks and maximum segment size, attempts PCI atomic operation enablement, reads VPD keyword `VU`, then registers the device. Registration scans already registered IB VUIDs and binds any match before inserting the Data Direct device into the global device list. IB registration performs the symmetric operation: it scans existing Data Direct devices first and then records the IB registration. PCI remove unregisters the device, prevents future affiliations, unbinds matching IB devices, disables the device, frees the VUID, and releases the object.

## Dependencies
The implementation depends on PCI core APIs, DMA mask APIs, VPD helpers, kernel lists and mutexes, and mlx5 IB helpers declared elsewhere, especially `mlx5_ib_data_direct_bind()` and `mlx5_ib_data_direct_unbind()`. It includes `mlx5_ib.h` for mlx5 device definitions and `data_direct.h` for its local public type.

## Integration Points
The file is a bridge between PCI device probing and RDMA device lifecycle. It expects IB-side code to register a VUID and Data Direct-side PCI probing to provide the same VUID from hardware VPD. The bind operation gives IB code access to the Data Direct device state, while remove and unregister unwind the affiliation.

## Risks
The two global lists are shared state and must only be accessed under `mlx5_data_direct_mutex`; missed locking would race probe, remove, and IB registration. `mlx5_data_direct_ib_reg()` uses `strcpy()` into a fixed VUID buffer, so callers must respect the expected VUID size. Binding and unbinding are invoked while holding the global mutex, so those hooks must not call back into this module in a way that deadlocks. VPD absence or malformed data prevents device registration.

## Test/Build Signals
Build coverage should catch missing PCI, DMA, or mlx5 IB symbol dependencies. Runtime signals include probe logs for VPD errors, successful binding when VUIDs match in either arrival order, unbind on PCI remove, and no warning from `mlx5_data_direct_ib_unreg()` during normal IB teardown.
