# Research: sources/linux/net/llc/llc_sap.c

## Purpose
`llc_sap.c` drives the LLC SAP component. It allocates outbound frames, processes SAP state-machine events, delivers connectionless PDUs to datagram sockets, and implements XID/TEST upper-layer send helpers.

## Important APIs/data structures
- `llc_alloc_frame()` allocates an skb with MAC and LLC headroom for U or I/S-style PDUs.
- `llc_save_primitive()` stores source LLC address and primitive type into `sockaddr_llc` control data.
- `llc_sap_rtn_pdu()` marks received UI/XID/TEST PDUs as indications.
- State-machine helpers find transitions, execute actions, update SAP state, and queue indicated skbs to sockets.
- `llc_build_and_send_test_pkt()` and `llc_build_and_send_xid_pkt()` create SAP primitive events.
- Datagram lookup and multicast delivery use the SAP local-address nulls hash and device hash.
- `llc_sap_handler()` is the SAP receive dispatcher.

## Control flow
Outbound XID/TEST calls fill event source/destination addresses in the skb and run the SAP state machine. Inbound SAP frames decode the local destination MAC/SAP; multicast frames are cloned to all matching datagram sockets on the device, while unicast frames perform an RCU local-address lookup. A matching socket is attached to the skb, the SAP PDU event is processed, and any indication marked by actions is converted to `sockaddr_llc` metadata and queued to the socket receive queue unless the socket is listening.

## Dependencies
The file depends on LLC core/SAP/connection/PDU/state headers, socket APIs, TCP state constants, Linux LLC sockaddr definitions, Ethernet/device helpers, skb allocation and cloning, RCU/nulls hash traversal, and SAP locks.

## Integration points
`llc_input.c` calls `llc_sap_handler()` for SAP-destined UI/XID/TEST frames. `llc_s_ac.c`, `llc_s_ev.c`, and `llc_s_st.c` provide the state-machine actions, predicates, and table. `llc_conn.c` shares SAP socket hash maintenance and handles stream sockets on the same SAP. `llc_output.c` and station code use the same allocation and MAC/PDU helpers.

## Risks
Multicast delivery batches socket references in a fixed stack array; clone failures skip individual sockets but must release references. Datagram lookup relies on RCU refcount revalidation due to `SLAB_TYPESAFE_BY_RCU`. `llc_sap_state_process()` dereferences `skb->sk` for indications, so callers must attach a socket before received PDU processing. Frame allocation only supports devices with known MAC header length. Indication delivery drops skbs if receive-queue insertion fails.

## Test/build signals
Build signals include SAP state table linkage and successful use of socket hash helpers. Runtime tests should cover frame allocation headroom, XID/TEST request send, UI/XID/TEST receive delivery, unicast datagram lookup, multicast fanout, no-socket drops, receive-queue backpressure, listener exclusion for indications, and concurrent socket removal during lookup.
