# Research: sources/linux/drivers/net/wan/hdlc_ppp.c

## Purpose
`hdlc_ppp.c` implements PPP over generic HDLC. It provides PPP HDLC headers, IP/IPv6 type translation, LCP/IPCP/IPV6CP control protocol state machines, timers, keepalive echo handling, and protocol selection through WAN ioctls.

## Important APIs/data structures
`struct hdlc_header` models the PPP HDLC address/control/protocol header. `struct cp_header` models PPP control protocol packets. `struct proto` stores per-control-protocol state, timer, PID, request ID, and restart counter. `struct ppp` groups LCP/IPCP/IPV6CP protocol state, a spinlock, keepalive timestamps/settings, request retry settings, and local IDs. `cp_table` is the PPP control protocol transition/action table. A module-wide `tx_queue` defers control packet transmission while locks are held.

## Control flow
`ppp_ioctl()` attaches the protocol with NRZ/CRC16, initializes default retry and keepalive values, installs header ops, sets `ARPHRD_PPP`, and marks the device dormant. `ppp_start()` initializes each CP instance and starts LCP. `ppp_cp_event()` applies the state table, sends Configure/Ack/Nak/Terminate/Reject packets, manages timers, and cascades IPCP/IPV6CP start/stop when LCP opens or closes. `ppp_rx()` validates HDLC and CP headers, handles LCP Protocol-Reject/Echo/Discard, parses Configure-Request options, and drives CP events. `ppp_timer()` retransmits CP requests or sends LCP Echo-Request and restarts LCP on keepalive timeout.

## Dependencies
The implementation uses the HDLC core, skb queues, timers, spinlocks, netdevice header ops, Linux protocol constants, and user privilege checks.

## Integration points
The registered `hdlc_proto` receives HDLC frames from `hdlc.c` and supplies `type_trans` for IP/IPv6 payloads. Control packets are sent back via `dev_queue_xmit()`. Upper layers see `ARPHRD_PPP` and IP/IPv6 payloads after PPP header stripping.

## Risks
The CP state table is compact and easy to regress with small changes. Control packets are queued globally, so locking assumptions around `tx_queue` are important. Unsupported CP options are rejected or NAKed with limited option support. Keepalive behavior can restart LCP if Echo-Replies are missed.

## Test/build signals
Runtime signals include PPP protocol selection, LCP/IPCP/IPV6CP up/down logs, IP/IPv6 packet translation, Echo-Request/Echo-Reply exchange, and no stuck timers after close. Build signals include references to `IF_PROTO_PPP` and the registered PPP HDLC protocol.
