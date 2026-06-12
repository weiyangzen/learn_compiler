# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_nic_dev.h

## Purpose
Defines the main NIC service private state and shared declarations for netdev operations, IRQ setup, RX mode work, MAC filter cleanup, and ethtool installation.

## Important APIs/Data Structures
`enum hinic3_flags` tracks interface up, MAC filter changes, RSS enable, and MAC filter update. RX mode and MAC filter state enums coordinate `hinic3_filter.c`. `struct hinic3_irq_cfg` binds queue-pair IRQ/NAPI/TXQ/RXQ state. `struct hinic3_dyna_txrxq_params` stores queue counts, depths, resource arrays, and IRQ configs. `struct hinic3_intr_coal_info` stores moderation defaults and DIM bounds. `struct hinic3_nic_dev` is the netdev private state for PCI/HWDEV/NIC IO, queues, RSS, IRQs, coalescing, workqueues, filters, events, and link state.

## Control Flow
`hinic3_main.c` allocates and initializes this state at auxiliary probe. `hinic3_netdev_ops.c` updates flags and queue params during open/close and ndo operations. `hinic3_irq.c` fills IRQ configs. `hinic3_filter.c` consumes filter lists and RX mode state.

## Dependencies
Includes VLAN and netdevice headers plus hardware config, hardware device, and management interface definitions. It forward-declares TX/RX/NIC IO structures via included module headers in users.

## Integration Points
This is the central service-level header shared by main, netdev ops, filter, IRQ, ethtool, and NIC config code. Exported declarations install netdev ops, set hardware features, initialize/uninitialize queue IRQs, schedule RX mode work, clean filters, and set ethtool ops.

## Risks
Many fields are accessed by asynchronous work, NAPI, IRQs, and netdev control paths, so lifetime and flag ordering are critical. VLAN bitmap sizing depends on the `unsigned long` element type. Queue arrays and IRQ configs must remain consistent with `q_params.num_qps`.

## Test/Build Signals
Compile-time users validate the shared structure. Runtime tests should cover probe/remove, open/close, RX mode updates, IRQ/NAPI, RSS enablement, VLAN operations, and delayed work cancellation.
