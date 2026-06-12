# Research: sources/linux/net/llc/llc_input.c

## Purpose
`llc_input.c` is the receive entry point for 802.2 LLC frames. It fixes skb header positions, classifies PDUs as station, SAP, connection, or invalid traffic, performs SAP lookup, and dispatches to registered LLC component handlers or lightweight upper-layer callbacks.

## Important APIs/data structures
- `llc_add_pack()` and `llc_remove_pack()` install/remove handlers for `LLC_DEST_SAP` and `LLC_DEST_CONN`.
- `llc_set_station_handler()` installs the null-DSAP station handler.
- `llc_pdu_type()` classifies U PDUs into SAP-destined UI/XID/TEST, connection-destined SABME/DISC/UA/DM/FRMR, or invalid.
- `llc_fixup_skb()` validates and advances skb headers past the LLC header, trims 802.2 length-framed payloads, and sets the transport header.
- `llc_rcv()` is the packet-type callback registered by `llc_core.c`.

## Control flow
`llc_rcv()` drops promiscuous other-host frames, ensures a private skb, validates the LLC header, and sends null-DSAP frames to the station handler. Non-null DSAP frames look up a SAP, classify the PDU, and either call the registered SAP/connection component handler, the SAP's direct receive callback, or both via an skb clone. When no handler is available, the skb is freed after optional direct callback delivery.

## Dependencies
The file depends on netdevice packet delivery, skb cloning and trimming helpers, SAP lookup from `llc_core.c`, PDU header macros from `llc_pdu.h`, and SAP structures from `llc_sap.h`. It uses memory barriers and `synchronize_net()` to publish/remove handlers safely.

## Integration points
`llc_core.c` registers `llc_rcv()` for `ETH_P_802_2`. `llc_sap.c` and `llc_conn.c` are expected to register SAP and connection handlers. `llc_station.c` registers the station handler for null DSAP XID/TEST responses. Upper protocols may receive cloned or original skbs through `sap->rcv_func`.

## Risks
Header fixup assumes enough linear data and correct Ethernet length fields; malformed frames must fail before PDU macros dereference headers. Handler arrays are lockless read-mostly state, so registration/removal ordering and `synchronize_net()` are important. When both a direct receive callback and LLC handler exist, clone allocation failure silently skips the direct callback but still runs LLC processing. Invalid PDU classification drops frames.

## Test/build signals
Build signals include exported handler registration symbols and `llc_rcv` linkage from the core packet type. Runtime tests should cover short frames, Ethernet length trimming, promiscuous drops, null DSAP station dispatch, unknown SAP drops, UI/XID/TEST SAP dispatch, connection PDU dispatch, direct callback-only SAPs, and handler removal races.
