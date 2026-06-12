# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_enet.h

## Purpose
`hns_enet.h` defines the private netdev-facing data structures and exported helper prototypes for the HNS Ethernet platform driver. It gives `hns_enet.c` and `hns_ethtool.c` a shared view of NIC state, ring/NAPI wrappers, and version-specific descriptor operations.

## Important APIs/Data Structures
`enum hns_nic_state` defines state bits for testing, resetting, reinitializing, down, disabled, removing, service initialization/scheduling, and reset requests. `struct hns_nic_ring_data` binds one HNAE ring to NAPI, CPU affinity, queue index, poll callback, optional packet post-processing, and finish callback. `struct hns_nic_ops` abstracts version-specific descriptor fill, TX space checks, and RX buffer-count extraction. `struct hns_nic_priv` is the netdev private state: firmware node, version, port, PHY mode/LED state, netdev/device pointers, AE handle, ring data, link state, timeout count, state bits, service timer/work, and AE notifier.

## Control Flow
The header has no executable flow. It enables the runtime flow where probe allocates `hns_nic_priv`, initializes ring data, assigns `hns_nic_ops`, and ethtool/netdev callbacks access the AE handle and state. Macros `tx_ring_data()` and `rx_ring_data()` index the first and second halves of the ring-data array.

## Dependencies
It includes Linux netdevice, firmware/OF MDIO, timer, and workqueue headers plus `hnae.h`. Consumers depend on HNAE handle, ring, and descriptor type definitions. Exported prototypes connect ethtool and core netdev code.

## Integration Points
`hns_ethtool.c` reads `hns_nic_priv` for AE operations, link state, PHY LED state, and test state. `hns_enet.c` owns allocation and lifecycle of these structures. AE/DSAF implementations provide the underlying queues and hardware operations referenced through `ae_handle`.

## Risks
The ring-data array convention is positional: TX entries occupy `[0, q_num)`, RX entries occupy `[q_num, 2*q_num)`. Any allocation, indexing, or queue-count mismatch breaks NAPI/IRQ routing. State bits are shared across timer/work/netdev/ethtool paths, so semantics must remain stable. `struct hns_nic_ops` must be fully initialized before TX/RX paths run.

## Test/Build Signals
Compile-time signals include successful inclusion from both netdev and ethtool sources. Runtime validation includes correct TX/RX ring indexing, service timer scheduling, reset/test state behavior, and ethtool callbacks safely finding initialized private state and AE handle.
