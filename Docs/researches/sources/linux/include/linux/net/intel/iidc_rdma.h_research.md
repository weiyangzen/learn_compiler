# Research: sources/linux/include/linux/net/intel/iidc_rdma.h

## Purpose
This header defines a newer Intel IDC RDMA core interface shared by LAN PCI drivers and RDMA auxiliary drivers. It provides common event, reset, protocol, core-device, and auxiliary-driver structures.

## Important APIs/Data Structures
- `enum iidc_rdma_event_type` lists MTU/TC before-after notifications, reset warnings, and critical errors.
- `struct iidc_rdma_event` carries a bitmap of event types and a register value.
- `enum iidc_rdma_reset_type` differentiates function and device resets.
- `enum iidc_rdma_protocol` identifies iWARP and RoCEv2 support.
- `struct iidc_rdma_core_dev_info` carries PCI device, auxiliary device, active protocol, and driver-private pointer.
- `struct iidc_rdma_core_auxiliary_dev` embeds an auxiliary device with core device info.
- `struct iidc_rdma_core_auxiliary_drv` embeds an auxiliary driver with an RDMA event handler callback.

## Control Flow
The core LAN PCI driver populates `iidc_rdma_core_dev_info`, exposes it through an auxiliary device, and invokes the auxiliary driver's `event_handler()` for RDMA-relevant changes. RDMA drivers inspect the protocol and private data, then use transport-specific headers for additional operations.

## Dependencies
The header depends on auxiliary bus, device, Ethernet, kernel, netdevice, and DSCP headers. It references PCI and bitmap helpers through included kernel headers.

## Integration Points
It is the common contract between Intel LAN drivers and RDMA auxiliary drivers. ICE and IDPF-specific headers build on these common structures and event/reset enumerations.

## Risks
Events are a bitmap, so handlers must tolerate multiple simultaneous event types. The `iidc_priv` pointer is driver-specific and requires correct casting by the matching transport-specific code. Reset notifications must be ordered carefully around resource teardown.

## Test/Build Signals
Build signals include LAN and RDMA auxiliary drivers using the common structures. Runtime signals include auxiliary probe/remove, MTU/TC event delivery, reset warning and critical-error handling, protocol selection, and private-data interpretation by the correct driver pair.
