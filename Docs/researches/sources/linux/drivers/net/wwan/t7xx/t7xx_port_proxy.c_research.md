# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_port_proxy.c

## Purpose
This file implements the t7xx port proxy: the multiplexing layer that maps CLDMA channels and queues to logical ports, sends CCCI-framed SKBs, dispatches received SKBs, handles normal versus early/fastboot port configurations, and applies modem-driven channel enablement.

## Important APIs/data structures
Static `t7xx_port_conf[]` defines normal AT, MBIM, optional MD log, MD/AP control, ADB, and MIPC ports. `t7xx_early_port_conf[]` defines the fastboot/dump dedicated queue port. Public APIs include `t7xx_port_proxy_reset`, `t7xx_port_alloc_skb`, `t7xx_ctrl_alloc_skb`, `t7xx_port_enqueue_skb`, `t7xx_get_port_mtu`, `t7xx_port_send_raw_skb`, `t7xx_port_send_ctl_skb`, `t7xx_port_send_skb`, receive dispatch functions, status notification, debug-port toggling, config switching, init/uninit, and channel enable/disable.

## Control flow
Initialization allocates a flexible `struct port_proxy`; configuration selection assigns port configs and initializes port state/ops. RX dispatch reads the CCCI header, rejects packets when modem state is invalid or channel is unknown, validates sequence ordering, strips the header, and calls the port receive operation. TX helpers push control and CCCI headers, select normal or exception queues based on FSM state, and submit to CLDMA. Port enumeration calls enable/disable callbacks by channel. Fastboot uses a dedicated queue path without CCCI channel lookup.

## Dependencies
It depends on CLDMA send/queue APIs, modem/FSM state, Linux list/SKB/waitqueue primitives, WWAN types, and port operation implementations from control, WWAN, and trace files.

## Integration points
CLDMA RX paths call the proxy receive functions. Control messages use proxy channel enablement. FSM state notifications fan out to each port. Modem ops reset sequences during reset/exception recovery. PCI sysfs debug-port toggling initializes or uninitializes debug-only ports.

## Risks
The proxy is sensitive to channel IDs, queue indices, and modem state. Returning `-ENOBUFS` preserves an SKB for retry, while other errors consume/drop; callers must honor that contract. Config switching uninitializes existing ports before assigning new configs, so in-flight users can race if state transitions are mishandled.

## Test/build signals
Signals include correct RX dispatch for AT/MBIM/control channels, fastboot port operation in LK stages, channel enablement after enumeration, sequence warnings on out-of-order packets, and clean uninit of normal/debug/early ports.
