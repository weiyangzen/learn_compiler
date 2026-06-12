# Research: sources/linux/include/linux/net/intel/iidc_rdma_idpf.h

## Purpose
This header defines IDPF-specific RDMA integration structures and operations on top of the common IIDC RDMA interface. It models vport auxiliary devices, mapped LAN memory regions, MSI-X resources, function type, vport control, reset requests, and synchronous virtchnl messaging.

## Important APIs/Data Structures
- `struct iidc_rdma_vport_dev_info` links an RDMA vport auxiliary device to the core auxiliary device, netdev, and vport ID.
- `struct iidc_rdma_vport_auxiliary_dev` and `struct iidc_rdma_vport_auxiliary_drv` wrap auxiliary bus objects and vport event handling.
- `enum iidc_function_type` distinguishes PF and VF functions.
- `struct iidc_rdma_lan_mapped_mem_region` describes MMIO region address, size, and start offset.
- `struct iidc_rdma_priv_dev_info` exposes MSI-X entries/count, function type, memory-region count, and mapped memory regions.
- Functions include `idpf_idc_vport_dev_ctrl()`, `idpf_idc_request_reset()`, and `idpf_idc_rdma_vc_send_sync()`.

## Control Flow
The IDPF LAN driver creates core and vport auxiliary devices with populated info structures. RDMA auxiliary drivers handle vport events, bring vport RDMA state up/down through `idpf_idc_vport_dev_ctrl()`, request reset, and exchange synchronous RDMA virtchnl messages through `idpf_idc_rdma_vc_send_sync()`.

## Dependencies
The header depends on `linux/auxiliary_bus.h` and expects common IIDC RDMA types such as `struct iidc_rdma_core_dev_info`, `struct iidc_rdma_event`, and `enum iidc_rdma_reset_type` to be available to the includer.

## Integration Points
It integrates the IDPF LAN driver, auxiliary bus, RDMA driver, netdev/vport model, mapped MMIO regions, MSI-X resources, and virtchnl control channel.

## Risks
The duplicate name `struct iidc_rdma_priv_dev_info` is transport-specific and conflicts conceptually with the ICE header's same struct tag if both are included in one translation unit. Memory-region count and endian-typed fields must be interpreted carefully. Synchronous virtchnl send/receive requires correct buffer sizing and length updates.

## Test/Build Signals
Build signals include IDPF RDMA users and include-order compatibility. Runtime signals include vport auxiliary probe/remove, vport up/down control, reset request handling, MSI-X and mapped-region exposure, and successful synchronous virtchnl message exchange with bounded receive lengths.
