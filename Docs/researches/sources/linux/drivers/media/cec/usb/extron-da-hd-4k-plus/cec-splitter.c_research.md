# Research: sources/linux/drivers/media/cec/usb/extron-da-hd-4k-plus/cec-splitter.c

## Purpose
This file implements CEC message policy for an HDMI splitter: it decides which CEC messages from the input should be forwarded to outputs, how output replies are aggregated back to the input, and how standby/wakeup/power/latency state stays consistent across output ports.

## Important APIs/Data Structures
It operates on `struct cec_splitter` and `struct cec_splitter_port` from `cec-splitter.h`. Exported helpers include `cec_splitter_unconfigured_output`, `cec_splitter_configured_output`, `cec_splitter_received_input`, `cec_splitter_received_output`, `cec_splitter_nb_transmit_canceled_output`, and `cec_splitter_poll`. It uses CEC core helpers such as `cec_msg_*`, `cec_ops_*`, and `cec_transmit_msg`.

## Control Flow
Input messages are filtered by opcode: standby and wakeup update splitter state and fan out commands, active source is rebroadcast, system audio mode can pass through, and power/latency queries are transformed into requests to all configured outputs. Output replies clear per-port sequence tracking and may aggregate average latency or transient power state before replying to the input adapter. Polling handles request timeouts and marks sinks lost after extended HPD low state.

## Dependencies
It depends on the CEC framework message construction/parsing helpers and on adapter state fields such as `is_configured`, `phys_addr`, and sequence numbers. It is used by the Extron driver’s per-port adapter callbacks.

## Integration Points
`extron-da-hd-4k-plus.c` calls these helpers from adapter configuration, received-message, canceled-transmit, and periodic polling paths. The header declares the private splitter contract.

## Risks
The policy relies on nonblocking CEC sequence numbers with a high marker bit. Incorrect sequence tracking can leave aggregated input replies stuck. Timeout paths take adapter locks and then call reporting helpers, so lock ordering with the main Extron driver matters.

## Test/Build Signals
Build success requires this helper object to link with the Extron driver. Runtime signals include correct fanout of standby/wakeup, sensible responses to Give Device Power Status and Request Current Latency, no repeated stuck pending sequences, and sink-lost detection after HPD low.
