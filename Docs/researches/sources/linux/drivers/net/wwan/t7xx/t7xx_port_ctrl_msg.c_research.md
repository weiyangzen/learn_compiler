# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_port_ctrl_msg.c

## Purpose
This file implements t7xx control-port message handling. It processes handshake, exception, driver-version, and port-enumeration control messages received over CLDMA control channels and forwards them into the modem FSM or port proxy.

## Important APIs/data structures
The public API is `t7xx_port_enum_msg_handler`, and the exported operations object is `ctl_port_ops`. The local `struct port_msg` describes a port enumeration message with head pattern, info word containing version/count, tail pattern, and channel data entries. `struct ctrl_msg_header` from `t7xx_port_proxy.h` is used for all control messages.

## Control flow
Control-port init starts a kthread per control port. Received SKBs are enqueued through `t7xx_port_enqueue_skb`; the thread waits on the port waitqueue, dequeues SKBs, and calls `control_msg_handler`. HS2 messages append MD/AP handshake events with payload data. Exception messages validate magic IDs, send replies when needed, and append FSM exception events. Port enumeration messages validate patterns/version/length, enable or disable channels via the port proxy, then acknowledge success or version mismatch to the modem.

## Dependencies
It depends on kthreads, SKB queues, bitfield helpers, device logging, the port/proxy headers, and FSM state monitor APIs.

## Integration points
The modem runtime handshake path consumes HS2 events appended here. Port enumeration enables WWAN ports after the modem reports available channels. Exception events feed `t7xx_state_monitor.c` exception recovery.

## Risks
Malformed control messages must be rejected without reading beyond SKB data; the file includes explicit length checks for port enumeration. The control thread owns queued SKBs and must free them on uninit. Exception messages are only valid in `MD_STATE_EXCEPTION`; accepting them in other states would corrupt FSM behavior.

## Test/build signals
Signals include HS2 handshake completion, port enumeration enabling expected WWAN ports, invalid pattern/version errors on malformed messages, exception event progression, and no leaked SKBs when control ports uninitialize.
