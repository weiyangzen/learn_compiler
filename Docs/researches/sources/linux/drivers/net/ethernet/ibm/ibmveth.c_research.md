# Research: sources/linux/drivers/net/ethernet/ibm/ibmveth.c

## Purpose

`ibmveth.c` implements the IBM Power Virtual Ethernet driver for VIO logical LAN devices. It registers a virtual netdev, communicates with the POWER hypervisor through hcalls, manages RX buffer pools and TX long-term buffers, handles NAPI receive processing, exposes ethtool/sysfs controls, and includes optional KUnit tests.

## Important APIs/Data Structures

- Module parameters `tx_copybreak`, `rx_copybreak`, `rx_flush`, and `old_large_send` tune copy/flush/offload behavior.
- `struct ibmveth_adapter` from `ibmveth.h` is the per-device state: VIO device, netdev, NAPI, reset work, DMA lists, TX long-term buffers, RX pools, RX queue, offload flags, and stats.
- RX pool helpers allocate, replenish, remove, harvest, and free `struct ibmveth_buff_pool` entries using correlators that encode pool and index.
- `ibmveth_netdev_ops` implements open, close, transmit, multicast, MTU, feature, MAC, and feature-check operations.
- `netdev_ethtool_ops` exposes driver info, link settings, stats, and TX channel count control.
- `ibmveth_driver` binds VIO `"network", "IBM,l-lan"` devices and supplies desired-DMA calculation.

## Control Flow

Probe reads VIO MAC and multicast-filter attributes, allocates a multiqueue Ethernet device, initializes NAPI, discovers firmware attributes with `h_illan_attributes()`, sets offload features, initializes RX buffer-pool kobjects, sets the default TX queue count, applies features, and registers the netdev.

Open enables NAPI, allocates buffer/filter list pages, allocates the coherent RX queue, maps lists, allocates per-TX-queue long-term buffers, registers the logical LAN with the hypervisor, allocates active RX pools, requests the IRQ, triggers initial replenish through the interrupt path, and starts queues. The interrupt handler disables VIO IRQs and schedules NAPI. Poll drains RX queue entries while budget remains, validates descriptors, copies small packets or harvests buffers, reconstructs large-send metadata/checksum state, submits packets through GRO, replenishes pools, then reenables IRQs with a final race check.

Transmit copies linear and fragmented SKB data into the queue's mapped long-term buffer, prepares descriptor flags for checksum/large-send, calls `h_send_logical_lan()` with retry on `H_BUSY`, updates stats, and consumes the SKB. Close disables NAPI/queues/IRQ, frees the logical LAN, unmaps/frees DMA resources and pools, and releases TX buffers. Reset work closes and reopens under RTNL.

## Dependencies

The file depends on netdev, NAPI, ethtool, DMA APIs, VIO, pSeries hypervisor calls, IOMMU/CMO support, TCP/IP checksum helpers, sysfs kobjects, workqueues, and optional KUnit.

## Integration Points

It integrates upward through the Linux netdev and ethtool APIs, sideways through per-pool sysfs attributes under the VIO device, and downward through hypervisor calls such as register/free logical LAN, add buffers, send logical LAN, multicast control, MAC change, VIO IRQ signaling, and ILLAN attributes.

## Risks

RX pool state is shared among hypervisor-owned descriptors, NAPI, sysfs reconfiguration, MTU changes, and reset work; correlator validation and producer/consumer indexes are critical. Feature changes close and reopen a running device, so failure rollback must preserve flags and pool state. TX copies whole packets into fixed long-term buffers and drops packets larger than the buffer. Firmware capability can change across migration, forcing fallback from multi-buffer RX hcalls. Kobject cleanup and netdev error paths must stay aligned to avoid leaks.

## Test/Build Signals

Build requires pSeries VIO and hcall support; optional `CONFIG_IBMVETH_KUNIT_TEST` adds tests for invalid correlator handling and RX queue buffer lookup. Runtime signals include VIO probe/register logs, successful `register_netdev`, open/close cycles, IRQ-driven NAPI RX, TX success/failure stats, ethtool channel/offload changes, sysfs pool updates, MTU changes, LPM fallback to single-buffer hcalls, and reset work recovering invalid pool state.
