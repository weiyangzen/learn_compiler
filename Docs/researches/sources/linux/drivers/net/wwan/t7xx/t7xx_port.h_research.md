# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_port.h

## Purpose
This header defines the logical port abstraction for t7xx CLDMA channels. It maps modem/AP channel IDs to port configuration, per-port operations, runtime state, RX queues, WWAN/debugfs attachments, and SKB send/allocation helpers.

## Important APIs/data structures
`enum port_ch` defines AP and MD channel numbers for control, AT, MBIM, ADB, logs, MIPC, DSS, and other channels. `struct port_ops` defines init, receive, modem-state notification, uninit, enable, and disable callbacks. `struct t7xx_port_conf` describes TX/RX channels, CLDMA queues, exception queues, path, ops, name, WWAN port type, and debug visibility. `struct t7xx_port` holds configuration, device pointers, sequence numbers, usage count, queue links, RX SKB queue, waitqueue, channel state, worker thread, and WWAN/log-specific handles.

## Control flow
The port proxy initializes `t7xx_port` instances from `t7xx_port_conf`, dispatches RX SKBs to `port_ops.recv_skb`, and sends TX SKBs through `t7xx_port_send_skb` or control-specific helpers. WWAN ports and control ports implement the operation callbacks.

## Dependencies
It depends on Linux device, mutex, SKB, waitqueue, spinlock, WWAN types, CLDMA IDs, and the t7xx PCI device context.

## Integration points
Port objects connect CLDMA queues to the WWAN core, control-message FSM, trace relay, and modem runtime feature/port enumeration handshakes.

## Risks
Channel IDs and queue indices are protocol ABI with the modem. Sequence numbers and `chan_enable` state determine whether packets are accepted, dropped, or warned as out-of-order. Debug-only ports are conditionally initialized, so code must handle absent WWAN/debugfs state.

## Test/build signals
Signals include successful creation of AT/MBIM/ADB/MIPC/fastboot/log ports as appropriate, correct channel enable/disable after port enumeration, sequence warnings only on real ordering issues, and successful control/WWAN SKB transmission.
