# Research: sources/linux/drivers/net/can/m_can/m_can.c

## Purpose
`m_can.c` is the common SocketCAN class driver for Bosch M_CAN IP. It implements register-level controller setup, Message RAM layout handling, RX/TX paths, interrupts or polling, error handling, bittiming, ethtool coalescing/WOL hooks, allocation/registration helpers, and suspend/resume services used by multiple transports.

## Important APIs/data structures
The central object is `struct m_can_classdev`, declared in `m_can.h`, which embeds `struct can_priv`, a netdevice, NAPI/RX offload state, clocks, reset control, Message RAM layout, TX FIFO state, and transport callbacks. The file defines M_CAN register offsets/bitfields, FIFO element formats (`struct id_and_dlc`, `struct m_can_fifo_element`), bittiming constants for core versions 3.0 and 3.1+, and exported APIs such as `m_can_class_allocate_dev()`, `m_can_class_register()`, `m_can_class_unregister()`, `m_can_check_mram_cfg()`, and power-management helpers.

## Control flow
Transport probes allocate a class device, fill bus-specific callbacks, and call `m_can_class_register()`. Registration starts clocks, deasserts reset, optionally registers RX offload, initializes timers, detects core version, sets CAN capabilities, and registers the netdevice. Opening powers the transceiver, starts clocks/reset, opens the CAN device, enables NAPI or RX offload, requests IRQs for IRQ-capable devices, configures the chip, and starts the queue. RX IRQs or polling read interrupt status, schedule NAPI for memory-mapped devices or process directly for peripherals, drain RX FIFO0, allocate CAN/CAN FD skbs, and acknowledge FIFO indices. TX writes Message RAM elements, stores echo skbs, submits TX buffers, then consumes TX event FIFO entries to update echo/statistics/BQL. Close stops queue, disables interrupts, cleans echo/TX state, releases IRQ/workqueue, asserts reset, and stops clocks.

## Dependencies
The class relies on transport-provided `m_can_ops` for register and FIFO access. It depends on CAN core/dev/rx-offload, netdevice/NAPI, clocks, reset, PHY transceiver, pinctrl, runtime PM, hrtimers, and firmware node properties such as `bosch,mram-cfg`.

## Integration points
`m_can_pci.c`, `m_can_platform.c`, and `tcan4x5x-core.c` instantiate this class with different I/O callbacks and power semantics. Userspace integrates through SocketCAN netdevices, iproute2 CAN link settings, ethtool coalescing and WOL, and timestamp metadata for RX offload ordering.

## Risks
Message RAM sizing is critical; invalid `bosch,mram-cfg` can cause FIFO overlap or out-of-range access. IRQ handling differs for level and edge-triggered integrations, and peripheral devices use threaded IRQ plus workqueue TX, so ordering and locking around `tx_fifo_in_flight` matter. Coalescing is only mutable while stopped and shares one hrtimer for RX/TX timing. Error-state handling depends on core version and errata workarounds.

## Test/build signals
Build should compile with each transport and exported symbols resolved. Runtime smoke tests include registering a CAN netdevice, configuring classic CAN and CAN FD bitrates, RX/TX echo accounting, bus-off/restart behavior, `ethtool -c/-C` validation where IRQ coalescing is supported, suspend/resume with and without wake source, and polling mode when no IRQ is provided.
