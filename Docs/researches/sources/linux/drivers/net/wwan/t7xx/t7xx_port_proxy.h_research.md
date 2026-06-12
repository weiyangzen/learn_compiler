# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_port_proxy.h

## Purpose
This header defines the t7xx port proxy contract, CCCI/control message headers, port-enumeration constants, queue limits, configuration identifiers, and exported proxy APIs.

## Important APIs/data structures
`struct port_proxy` owns RX-channel lists, queue-to-port lists, device pointer, active config ID, port count, and flexible port array. `struct ccci_header` is the framing header for CLDMA port packets. `struct ctrl_msg_header` frames control messages. Constants define control IDs, exception magic values, port-info bit fields, enumeration patterns/version, and RX queue limits. Exported ops objects are `wwan_sub_port_ops`, `ctl_port_ops`, and optional `t7xx_trace_port_ops`.

## Control flow
The header supports proxy setup, reset, config switching, channel enable/disable, receive dispatch, dedicated-queue receive dispatch, and modem-state notification. Implementations use the declared structures to route CLDMA traffic to port operations.

## Dependencies
It includes Linux list/device/SKB/types helpers, CLDMA definitions, modem operations, and port definitions.

## Integration points
CLDMA, modem ops, control message handling, WWAN ports, trace ports, and FSM state monitor all share this API. Port enumeration data from the modem is parsed using the constants here.

## Risks
CCCI header and control IDs are protocol ABI. Queue limits affect backpressure behavior. `PORT_CH_ID_MASK` indexing requires channel IDs to map safely into `rx_ch_ports`.

## Test/build signals
Build validates all proxy users. Runtime signals include successful parsing of CCCI/control messages, bounded RX queues, expected WWAN port enablement, and correct behavior with debugfs trace ports enabled or disabled.
