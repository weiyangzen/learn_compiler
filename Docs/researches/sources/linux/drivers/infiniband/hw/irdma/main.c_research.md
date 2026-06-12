# Research: sources/linux/drivers/infiniband/hw/irdma/main.c

## Purpose
`main.c` is the module entry/exit file for the IRDMA driver subset and also owns gen3 vport auxiliary binding. It registers global network notifiers, registers/unregisters auxiliary drivers for gen1/gen2/gen3 paths, logs invalid MTU settings, and creates/removes RDMA devices for IDPF vports.

## Important APIs/Data Structures
- `irdma_init_module()` and `irdma_exit_module()` are the module lifecycle functions.
- Notifier blocks route inet, inet6, netevent, and netdevice events to handlers declared in `main.h`.
- `ig3rdma_vport_auxiliary_drv` handles `"idpf.8086.rdma.vdev"` vport devices.
- `ig3rdma_vport_probe()` allocates `struct irdma_device`, connects it to an existing gen3 core `struct irdma_pci_f`, initializes runtime hardware, and registers the IB device.
- `irdma_log_invalid_mtu()` reports MTU values too low for IPv4/IPv6 RDMA traffic.

## Control Flow
Module init registers the gen1 i40e auxiliary driver, gen2 ice core driver, gen3 IDPF core driver, and gen3 vport driver in order; failures unregister previously registered drivers before returning. After all registrations succeed, network notifiers are registered.

Gen3 vport probe retrieves RF state from the core auxiliary device, allocates the verbs-facing device, fills vport/netdev/RoCE defaults, calls `irdma_rt_init_hw()`, registers the IB device, and stores driver data. Vport remove unregisters the IB device. Module exit unregisters notifiers and all auxiliary drivers.

## Dependencies
The file includes `main.h` and `<linux/net/intel/iidc_rdma_idpf.h>`. It depends on exported auxiliary drivers from `i40iw_if.c`, `icrdma_if.c`, and `ig3rdma_if.c`, plus runtime init/registration helpers declared in `main.h`.

## Integration Points
`main.c` is the top-level registration point tying the per-generation interface files together. It separates gen3 core control setup (`ig3rdma_if.c`) from vport runtime/IB registration. Network notifiers feed address, route, and netdev changes into handlers implemented elsewhere in the driver.

## Risks
Module registration and unregister order must stay balanced. In `ig3rdma_vport_probe()`, `ib_alloc_device()` is not checked before dereferencing `iwdev`, so allocation failure would be unsafe in this source as written. Vport lifetime depends on a valid core RF pointer stored on the core auxiliary device.

## Test/Build Signals
Build signals include auxiliary driver type compatibility and notifier handler declarations. Runtime signals include module load/unload, all auxiliary drivers registering, vport probe/remove, MTU warning logs, network notifier registration, and clean rollback when any auxiliary registration fails.
