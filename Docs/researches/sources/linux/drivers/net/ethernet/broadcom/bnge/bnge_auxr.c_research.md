# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_auxr.c

## Purpose
This file implements BNGE's auxiliary-device bridge for RDMA/RoCE support. It creates and destroys an auxiliary device, shares MSI-X and BAR metadata with the auxiliary driver, and exports registration and firmware-message APIs for the RDMA side.

## Important APIs/Data Structures
- `bnge_rdma_aux_device_init()`, `bnge_rdma_aux_device_add()`, `bnge_rdma_aux_device_del()`, and `bnge_rdma_aux_device_uninit()` manage auxiliary-device lifecycle.
- `bnge_register_dev()` and `bnge_unregister_dev()` are exported for the auxiliary RDMA driver to claim and release resources.
- `bnge_send_msg()` is exported to let the auxiliary driver send HWRM firmware messages through BNGE.
- `bnge_fill_msix_vecs()` copies allocated IRQ vectors, ring indices, and doorbell offsets into `bnge_msix_info`.
- `bnge_aux_dev_release()` releases IDA IDs and allocated auxiliary state.

## Control Flow
Core probe calls `bnge_rdma_aux_device_init()` after doorbell BAR mapping when RoCE is enabled. Initialization allocates an auxiliary wrapper, an IDA id, an `auxiliary_device`, a `bnge_auxr_dev`, and `bnge_auxr_info`, then fills shared device information. After netdevice and IRQ allocation, `bnge_rdma_aux_device_add()` registers the auxiliary device and links the netdevice pointer. The RDMA auxiliary driver later calls `bnge_register_dev()` to request MSI-X resources and receives vector metadata. Removal deletes the auxiliary device, frees network resources, and uninitializes auxiliary state; release frees all allocations.

## Dependencies
- Depends on Linux auxiliary bus, IDA, PCI, netdevice locking, IRQ metadata, and HWRM request helpers.
- Depends on `bnge.h` for `struct bnge_dev`, IRQ table, doorbell, flags, and PCI driver data.
- Depends on `bnge_auxr.h` for exported auxiliary structures and constants.

## Integration Points
- Called from `bnge_core.c` probe and remove paths around IRQ and netdevice setup.
- Exports symbols used by an external auxiliary RDMA driver.
- Shares firmware access by wrapping BNGE HWRM request allocation, replacement, timeout, send, response copy, and drop.
- Exposes RoCE support flags based on BNGE feature flags.

## Risks
- Auxiliary lifecycle has split init/add/delete/uninit phases; error paths must call the matching cleanup function for the phase reached.
- Resource registration locks both the netdevice and auxiliary mutex; callers must avoid lock-order inversions with netdevice teardown.
- `bnge_send_msg()` copies firmware responses up to caller-provided limits, so caller buffer sizing is important.
- If auxiliary add fails, the code clears RoCE flags; later paths must tolerate partial RDMA setup being disabled.

## Test/Build Signals
- Build coverage requires auxiliary bus support and all BNGE HWRM helpers.
- Runtime signals include successful auxiliary-device ID allocation, no "Failed to add auxiliary device for ROCE" warning, successful RDMA `bnge_register_dev()` calls, populated MSI-X vector metadata, and clean release during PCI remove.
