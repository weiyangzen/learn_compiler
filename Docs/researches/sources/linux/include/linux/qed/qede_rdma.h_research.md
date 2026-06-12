# Research: sources/linux/include/linux/qed/qede_rdma.h

## Purpose
This header defines the coupling contract between the QEDE Ethernet driver and the QEDR RDMA/RoCE driver. It lets the RDMA driver register callbacks and lets QEDE notify RDMA code about device lifecycle and network events.

## Important APIs/data structures
`enum qede_rdma_event` names the cross-driver events: up, down, address change, close, and MTU change. `struct qede_rdma_event_work` packages an event into a list/workqueue item with an opaque pointer. `struct qedr_driver` is the callback table supplied by the RDMA driver, including `add`, `remove`, and `notify`. Public APIs are `qede_rdma_register_driver`, `qede_rdma_unregister_driver`, `qede_rdma_supported`, and the device event helpers under `CONFIG_QED_RDMA`.

## Control flow
RDMA support begins when a `qedr_driver` registers. QEDE later calls `qede_rdma_dev_add()` to create an RDMA device and invokes open, close, address-change, MTU-change, and removal helpers as network state changes. When `CONFIG_QED_RDMA` is disabled, most helpers compile to no-ops and `qede_rdma_dev_add()` returns success.

## Dependencies
The header depends on PCI, netdevice, types, and workqueue definitions. It forward-declares `qedr_dev`, `qed_dev`, and `qede_dev`, so consumers do not need full device definitions to hold pointers.

## Integration points
The main integration is the QEDE net driver publishing state transitions to a separately registered QEDR driver. The `add` callback bridges `struct qed_dev`, `struct pci_dev`, and `struct net_device` into an RDMA device.

## Risks
The disabled-config no-op path can hide missing RDMA behavior in builds without `CONFIG_QED_RDMA`. Callback ordering and object lifetime are critical because event work carries opaque pointers and cross-driver device references.

## Test/build signals
Build coverage should include both `CONFIG_QED_RDMA=y/m` and disabled cases. Useful signals are successful QEDE/QEDR module builds, RDMA device creation/removal during link transitions, and absence of stale event work during recovery paths.
