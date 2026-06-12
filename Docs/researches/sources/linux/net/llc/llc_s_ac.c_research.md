# Research: sources/linux/net/llc/llc_s_ac.c

## Purpose
`llc_s_ac.c` implements actions for the LLC SAP state machine. These actions deliver received UI/XID/TEST PDUs upward or build and transmit connectionless UI, XID, and TEST command/response frames.

## Important APIs/data structures
- `llc_sap_action_unitdata_ind()`, `llc_sap_action_xid_ind()`, and `llc_sap_action_test_ind()` mark received PDUs for upper-layer delivery through `llc_sap_rtn_pdu()`.
- `llc_prepare_and_xmit()` adds the MAC header, clones the skb, preserves ownership, and queues the clone for transmit.
- `llc_sap_action_send_ui()`, `llc_sap_action_send_xid_c()`, and `llc_sap_action_send_test_c()` build command PDUs from primitive event addresses.
- `llc_sap_action_send_xid_r()` and `llc_sap_action_send_test_r()` allocate response frames from received command PDUs.
- `llc_sap_action_report_status()` is a placeholder action returning success.

## Control flow
Primitive request actions read source/destination LLC addresses from the SAP event stored in the skb, initialize the LLC header, initialize the specific U-format command, then transmit a clone after MAC-header setup. Received XID/TEST command response actions decode the original source/destination MAC and SSAP, allocate a new U-frame, fill response headers, copy or synthesize response payload, build the MAC header, and transmit. Indication actions do not queue to the socket directly; they set state used by `llc_sap_state_process()`.

## Dependencies
The file depends on netdevice transmit APIs, LLC PDU builders/decoders, SAP event structures, SAP driver helpers, socket ownership APIs, Ethernet header fields, and allocation through `llc_alloc_frame()`.

## Integration points
`llc_s_st.c` references these functions in transition action arrays. `llc_sap.c` drives them and handles final skb delivery or freeing. `llc_station.c` implements similar station-level null-DSAP XID/TEST response logic. `llc_output.c` supplies the shared MAC header helper.

## Risks
`llc_prepare_and_xmit()` transmits a clone and leaves original skb cleanup to SAP state processing; changing this ownership model can double-free or leak. TEST response sizing derives from Ethernet length minus U-header length and depends on prior frame validation. Response builders must reverse source/destination addresses correctly. Some actions return `1` for failure while transmit helpers may return negative errno, so table processing treats any nonzero as failure.

## Test/build signals
Build signals include all actions matching `llc_sap_action_t` signatures and resolving from the SAP state table. Runtime tests should cover UI command send, XID command/response, TEST command/response with payload, multicast and unicast SAP delivery, clone allocation failure, MAC-header failure, and indication delivery into socket receive queues.
