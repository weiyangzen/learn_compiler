# Research: sources/linux/drivers/net/wan/hdlc_x25.c

## Purpose
`hdlc_x25.c` implements X.25 over generic HDLC by binding an HDLC netdevice to the kernel LAPB layer and presenting X.25 pseudo-header events to upper layers.

## Important APIs/data structures
`struct x25_state` stores `x25_hdlc_proto` settings, an `up` flag protected by `up_lock`, an RX queue, and a tasklet used to feed queued X.25 packets into the network receive path. LAPB callbacks include connect/disconnect confirmations/indications, data indication, and data transmit. The registered `hdlc_proto` supplies open/close/ioctl/netif_rx/xmit.

## Control flow
`x25_ioctl()` validates X.25 settings or fills backward-compatible defaults, attaches HDLC with NRZ/CRC16, allocates `x25_state`, initializes queue/tasklet/lock, sets `ARPHRD_X25`, and adjusts headroom for LAPB headers. `x25_open()` registers LAPB callbacks, maps settings into LAPB parameters, and marks the state up. TX packets must carry a one-byte X.25 pseudo header; data is sent with `lapb_data_request`, while connect/disconnect pseudo packets call LAPB request APIs. LAPB callbacks queue connect, disconnect, and data indications with X.25 pseudo headers and schedule the tasklet. Raw HDLC RX is passed to `lapb_data_received()`.

## Dependencies
The file depends on the HDLC core, LAPB APIs, X.25 type translation, tasklets, skb queues, spinlocks, user-copy helpers, and WAN ioctl definitions.

## Integration points
The HDLC hardware driver provides the physical line. The LAPB layer provides reliable link-layer state and calls back into this file for network-facing indications and frame transmit. Upper layers receive `ARPHRD_X25` packets through `netif_receive_skb_core()`.

## Risks
The pseudo-header contract is required on TX; packets shorter than one byte are dropped. `x25_open()` can return errors after `lapb_register()` if parameter setup fails, so cleanup expectations should be reviewed around failure paths. Tasklet and queue teardown must race safely with close.

## Test/build signals
Signals include successful `IF_PROTO_X25` configuration, LAPB registration, connect/disconnect indications, data delivery through the tasklet queue, and error counters for bad LAPB RX.
