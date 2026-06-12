# Research: sources/linux/net/llc/llc_station.c

## Purpose
`llc_station.c` implements the LLC station component for null-DSAP XID and TEST commands. It registers a station receive handler that replies to station-level discovery/test frames without involving a specific SAP.

## Important APIs/data structures
- `llc_stat_ev_rx_null_dsap_xid_c()` and `llc_stat_ev_rx_null_dsap_test_c()` identify U-format command PDUs with DSAP zero.
- `llc_station_ac_send_xid_r()` builds a null-DSAP XID response with class/window information.
- `llc_station_ac_send_test_r()` builds a TEST response and copies payload data from the request.
- `llc_station_rcv()` dispatches recognized station events and frees the input skb.
- `llc_station_init()` and `llc_station_exit()` install or remove the handler through `llc_set_station_handler()`.

## Control flow
`llc_input.c` routes frames with DSAP zero to the registered station handler. The handler tests for XID command first, then TEST command. Matching actions allocate a U-format response frame, decode the request source MAC and SSAP as the response destination, set DSAP zero as the source SAP, initialize the response PDU, build a MAC header from the local device address to the requester, and transmit. The original skb is always freed after handling.

## Dependencies
The file depends on LLC core handler registration, SAP frame allocation, connection/SAP action and event headers for shared declarations, PDU builders/decoders, Ethernet length fields, skb allocation, and netdevice transmit helpers.

## Integration points
`llc_input.c` owns the null-DSAP dispatch point and calls the installed handler. `llc_sap.c` supplies `llc_alloc_frame()`, while `llc_output.c` supplies `llc_mac_hdr_init()`. PDU helpers encode XID and TEST responses. Module setup outside this file must call station init/exit.

## Risks
TEST response sizing derives from the Ethernet length field minus the U-header length and requires the receive path to have validated the frame. Transmit errors free the newly allocated skb only in the MAC-header failure path; once queued to `dev_queue_xmit()`, ownership transfers. Only XID and TEST null-DSAP commands are handled; all other station frames are silently dropped.

## Test/build signals
Build signals include station handler registration symbols and PDU helper references resolving. Runtime tests should cover null-DSAP XID response, null-DSAP TEST response with payload, short or malformed TEST frames, MAC-header failure cleanup, unrecognized null-DSAP drops, and handler removal causing input drops.
