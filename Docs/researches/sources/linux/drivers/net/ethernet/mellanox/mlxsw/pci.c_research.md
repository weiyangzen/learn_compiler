# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/pci.c

## Purpose
`pci.c` implements the high-throughput PCI transport for `mlxsw`. It handles PCI probe/remove/reset, command mailbox execution, firmware area mapping, async queue setup, MSI-X interrupt handling, NAPI TX/RX completion processing, SKB transmission, packet reception, and registration with the common `mlxsw_core` bus layer.

## Important APIs/Data Structures
- `struct mlxsw_pci` is the transport private state: PCI device, BAR mapping, command mailboxes, firmware area pages, queue groups, bus info, CQE capabilities, IRQ/NAPI devices, and selected profile modes.
- `struct mlxsw_pci_queue` represents SDQ, RDQ, CQ, or EQ rings with DMA memory, producer/consumer counters, type-specific state, and locks.
- `struct mlxsw_pci_queue_elem_info` tracks per-descriptor DMA element data, RX pages, and TX SKBs.
- `mlxsw_pci_bus` implements `struct mlxsw_bus` with init/fini, command execution, SKB TX, clock reads, and mode accessors.
- `mlxsw_pci_driver_register()` injects probe/remove/shutdown/error handlers into a caller-provided PCI driver.

## Control Flow
PCI probe enables the device, requests BARs, sets DMA mask, maps BAR0, initializes command mailboxes, fills `bus_info`, and registers with core. Core bus init resets or waits for the device, allocates MSI-X, queries firmware, validates command interface and BAR offsets, maps firmware area pages, reads board info, queries resources, chooses CQE version, configures the profile, initializes dummy NAPI devices, creates EQ/CQ/SDQ/RDQ rings, and requests the EQ IRQ. EQ interrupts schedule a tasklet, which reads EQEs, arms the EQ, and schedules NAPI on active CQs. RX NAPI consumes CQEs, builds SKBs from page-pool pages, fills `mlxsw_rx_info`, handles mirror/sample metadata, timestamps, and passes packets to `mlxsw_core_skb_receive()`. TX maps SKB fragments into WQEs, rings the SDQ doorbell, and TX CQ completion unmaps fragments and consumes or forwards timestamped SKBs.

## Dependencies
The file depends on PCI, MSI-X, DMA coherent mapping, NAPI, page_pool, SKB APIs, VLAN/FCS constants, and internal headers `pci_hw.h`, `pci.h`, `core.h`, `cmd.h`, `port.h`, `resources.h`, and `txheader.h`. It uses many command helpers for queue ownership transitions, firmware queries, profile setup, and firmware-area mapping.

## Integration Points
This is the packet-capable `mlxsw` bus implementation. It supplies core command execution through CIR registers, packet TX/RX through SDQ/RDQ/CQ/EQ rings, PTP timestamp reads via BAR offsets, and reset support through the bus feature flags. Upper drivers register PCI IDs through the wrapper in `pci.h`.

## Risks
Queue initialization has strict hardware capability assumptions for queue counts and descriptor sizes. DMA mapping and page-pool recycling must stay balanced on every RX/TX error path. CQE version selection must align with firmware resources and SDQ support. Reset flows choose between PCI reset-at-disable and software reset based on MCAM capability; failures leave the device unregistered. Command execution is serialized by a mutex and can timeout if CIR GO bit is stuck. Interrupt/tasklet/NAPI ordering is sensitive to doorbell and memory barriers.

## Test/Build Signals
Build requires PCI, page_pool, NAPI, and `mlxsw` command/resource helpers. Runtime signals include successful PCI probe and core registration, firmware query/profile setup, MSI-X allocation, async queue creation, packet RX/TX through NAPI, no DMA mapping leaks, valid PTP clock reads where supported, and clean reset_prepare/reset_done recovery.
