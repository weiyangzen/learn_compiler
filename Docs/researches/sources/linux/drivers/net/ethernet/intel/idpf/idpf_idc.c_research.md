# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_idc.c

## Purpose
`idpf_idc.c` implements IDPF inter-driver communication for RDMA auxiliary devices. It creates core and vport auxiliary devices, passes mapped LAN memory and MSI-X information to the RDMA side, relays reset and MTU events, and exports callbacks that an auxiliary RDMA driver can call back into the LAN driver.

## Important APIs/Data Structures
The file uses `DEFINE_IDA(idpf_idc_ida)` to allocate unique auxiliary device IDs. Core-level state is stored in `struct iidc_rdma_core_dev_info` and `struct iidc_rdma_priv_dev_info`; vport-level state uses `struct iidc_rdma_vport_dev_info`. Auxiliary device wrappers include `struct iidc_rdma_core_auxiliary_dev` and `struct iidc_rdma_vport_auxiliary_dev`.

Public functions include `idpf_idc_init()`, `idpf_idc_init_aux_core_dev()`, `idpf_idc_deinit_core_aux_device()`, `idpf_idc_deinit_vport_aux_device()`, `idpf_idc_vdev_mtu_event()`, `idpf_idc_issue_reset_event()`, and exported RDMA callbacks `idpf_idc_vport_dev_ctrl()` and `idpf_idc_request_reset()`.

## Control Flow
`idpf_idc_init()` checks whether RDMA capability and device-specific IDC initialization are enabled before delegating to `adapter->dev_ops.idc_init()`. Core auxiliary initialization allocates `cdev_info`, private data, mapped-memory region descriptors for each LAN BAR range in `adapter->hw.lan_regs`, initializes RDMA MSI-X data when present, and registers a core auxiliary device.

Vport auxiliary initialization checks the create-vport response flag `VIRTCHNL2_VPORT_ENABLE_RDMA`, allocates vport RDMA info, attaches the netdev/core auxiliary pointer, and registers a vport auxiliary device. The vport device control callback creates all vport auxiliary devices when RDMA core reports "up" and unregisters them when it reports "down".

Reset requests from RDMA set `IDPF_HR_FUNC_RESET` and queue `adapter->vc_event_task` unless reset is already in progress. Reset and MTU notification paths build `struct iidc_rdma_event`, lock the auxiliary device, check for a bound driver, and call its event handler if present.

## Dependencies
The file depends on Linux auxiliary bus APIs, IDA allocation, PCI driver data, bitmaps, and IDPF capability/reset helpers. It also relies on `idpf_virtchnl.h` for RDMA vport enablement from create-vport responses and on device-specific `adapter->dev_ops.idc_init()`. Memory region metadata is taken from `adapter->hw.lan_regs`.

## Integration Points
`idpf_lib.c` calls IDC initialization after successful hard-reset recovery and deinitializes vport auxiliary devices during vport deallocation. MTU soft reset calls `idpf_idc_vdev_mtu_event()` before and after changing MTU. Hard reset calls `idpf_idc_issue_reset_event()` before tearing down core virtchnl state. `idpf_intr_req()` reserves RDMA MSI-X vectors that are later published through the IDC core private data.

## Risks
Auxiliary device naming uses a stack buffer assigned to `adev->name`; correctness depends on the auxiliary core copying or consuming the name during registration. The source in this subset shows an extra closing brace after `idpf_unplug_aux_dev()`, which would be a compile failure if not corrected elsewhere. `idpf_idc_vport_dev_up()` overwrites `err` while iterating vports and returns only the last error, so earlier failures can be masked. Event paths lock `vdev_info->adev->dev` or `cdev_info->adev->dev` after only partial null checks; deinit ordering must guarantee the info object and auxiliary pointer remain valid while events can fire.

## Test/Build Signals
Build signals include successful compilation with auxiliary bus and exported symbols enabled. Runtime signals include auxiliary devices appearing for RDMA-capable adapters, RDMA driver bind/unbind events invoking `idpf_idc_vport_dev_ctrl()`, reset requests queuing `vc_event_task`, and MTU changes delivering before/after events without use-after-free during vport teardown.
