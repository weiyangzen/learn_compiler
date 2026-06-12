# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_aux.c

## Purpose
`ionic_aux.c` bridges the Ionic Ethernet driver to auxiliary devices, primarily exposing an RDMA auxiliary device when the LIF advertises RDMA capability, and exports a helper for RDMA-triggered LIF reset.

## Important APIs/Data Structures
The file uses a static `DEFINE_IDA(aux_ida)` for auxiliary-device IDs. `ionic_auxbus_register()` allocates `struct ionic_aux_dev`, initializes `auxiliary_device` fields, and adds it to the auxiliary bus. `ionic_auxbus_unregister()` deletes/uninitializes the device under `lif->adev_lock`. `ionic_request_rdma_reset()` issues `IONIC_CMD_RDMA_RESET_LIF` through the device command path and is exported in the `"NET_IONIC"` namespace.

## Control Flow
Registration first checks `lif->ionic->ident.lif.capabilities` for `IONIC_LIF_CAP_RDMA`; if absent, it succeeds without creating an auxiliary device. If present, it allocates state, allocates an ID, sets the auxiliary name to `"rdma"`, parents it under the PCI device, initializes it, adds it, and stores the pointer in `lif->ionic_adev`. Unregister locks the LIF auxiliary-device mutex, deletes/uninitializes any existing device, and clears the pointer. RDMA reset locks `ionic->dev_cmd_lock`, rings the devcmd, waits for completion, then logs failures.

## Dependencies
This file depends on Linux auxiliary bus, IDA allocation, Ionic core state from `ionic.h`, LIF state from `ionic_lif.h`, and declarations from `ionic_aux.h`. It relies on firmware command definitions in the included Ionic headers.

## Integration Points
`ionic_bus_pci.c` calls `ionic_auxbus_register()` after LIF registration and `ionic_auxbus_unregister()` during remove/reset. Auxiliary RDMA drivers discover the `"ionic.rdma"` style auxiliary device and can use the exported reset helper. The release callback ties auxiliary device lifetime to IDA cleanup and state free.

## Risks
The LIF capability check must match firmware truth; otherwise RDMA devices may be missing or exposed incorrectly. Registration has multiple allocation/init/add failure paths, and each must release IDA and memory exactly once. Unregister must coordinate with RDMA users through auxiliary core lifetime rules. Reset uses the shared devcmd lock and can block other firmware operations.

## Test/Build Signals
Build requires `CONFIG_AUXILIARY_BUS`, selected by Ionic Kconfig. Runtime signals include auxiliary device creation only when RDMA capability is set, clean removal without ID leaks, successful RDMA client binding/unbinding, and `ionic_request_rdma_reset()` returning or warning appropriately under firmware reset tests.
