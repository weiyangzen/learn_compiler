# Research: sources/linux/drivers/tty/ipwireless/hardware.c

## Purpose
This file implements the IPWireless PCMCIA hardware transport layer. It handles low-level I/O register access, packet fragmentation and reassembly, setup protocol negotiation, interrupt/tasklet processing, modem-control packets, receive queueing, and callbacks into the network layer.

## Important APIs/data structures
`struct ipw_hardware` contains register mappings, hardware version/MTU, spinlock, setup timer state, TX priority queues, RX queues/pool, flow-control flags, modem-control lines, fragment assemblers, tasklet/work items, and network/reboot callbacks. `struct ipw_tx_packet` tracks outbound packet payload, priority/fragments, and completion callback. `struct ipw_rx_packet` stores assembled inbound packets. Network-layer headers use `struct nl_first_packet_header`, `struct nl_packet_header`, and `union nl_packet`.

## Control flow
Creation initializes queues, locks, tasklet, work item, and setup timer. Hardware init records I/O resources and generation-specific registers. The setup timer schedules initial setup work, which resets/enables hardware, sends a version query, and on response queues config/open/control/info setup packets. Interrupt handlers for v1 and v2/v3 update `tx_ready`/`rx_ready`, acknowledge hardware, and schedule the tasklet. The tasklet sends queued packets by priority and drains hardware receive packets until no more work remains. Completed RX packets are delivered in process context by `ipw_receive_data_work()`.

## Dependencies
It depends on Linux I/O port/MMIO helpers, interrupts, tasklets, timers, workqueues, lists, spinlocks, allocation APIs, and local headers `hardware.h`, `setup_protocol.h`, `network.h`, and `main.h`.

## Integration points
Public APIs are consumed by the rest of the IPWireless driver through `hardware.h`. The hardware layer calls `ipwireless_network_packet_received()`, `ipwireless_network_notify_control_line_change()`, and `ipwireless_ppp_mru()` on the associated network object. The driver entry layer passes PCMCIA resources, IRQs, and reboot callback data.

## Risks
The code is concurrency-heavy: interrupt handlers, tasklet, workqueue, timer, and teardown all share `ipw_hardware` state. RX backpressure depends on `rx_bytes_queued` and `blocking_rx`. Bitfield byte order is manually swapped for big-endian builds. v2/v3 interrupt handling has fallback between `memreg_tx_new` and `memreg_tx_old` plus serial-number duplicate suppression, which is subtle. Teardown must stop interrupts and flush work before freeing queues and assemblers.

## Test/build signals
Build signals include successful linkage with `main.o`, `network.o`, and `tty.o` under `CONFIG_IPWIRELESS`. Runtime signals include setup retry logs, "card is ready", packet send callbacks, network packet delivery, control-line notifications, correct card-removal interrupt behavior, and no callbacks after `ipwireless_stop_interrupts()`/free.
