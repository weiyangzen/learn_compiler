# Research: sources/linux/include/net/llc_sap.h

## Purpose
This header declares SAP-level frame allocation, primitive preservation, return-PDU handling, and Type 1 TEST/XID packet construction helpers. It is a small bridge between SAP state actions and lower-level frame/PDU construction.

## Important APIs/data structures
- `llc_sap_rtn_pdu` returns or transmits a PDU associated with a SAP.
- `llc_save_primitive` records a primitive value in an skb for a socket.
- `llc_alloc_frame` allocates an LLC frame for a socket, device, PDU type, and data size.
- `llc_build_and_send_test_pkt` constructs and sends a TEST packet from a received skb, destination MAC, and destination SAP.
- `llc_build_and_send_xid_pkt` constructs and sends an XID packet from a received skb, destination MAC, and destination SAP.

## Control flow
SAP actions allocate frames, preserve primitive metadata when needed, initialize Type 1 PDU contents through `llc_pdu.h`, and send or return packets through SAP-level helpers. TEST/XID helpers are used for management request/response flows after SAP event classification.

## Dependencies
The header includes `asm/types.h` and forward-declares `struct llc_sap`, `struct net_device`, `struct sk_buff`, and `struct sock`. Implementations depend on LLC SAP state, PDU builders, device transmission, and socket skb metadata conventions.

## Integration points
Action functions declared in `llc_s_ac.h` call these helpers to implement SEND_UI, SEND_XID, and SEND_TEST behavior. Core SAP definitions from `llc.h` provide SAP identity and receive callbacks, while `llc_pdu.h` supplies Type 1 PDU encoding.

## Risks
Frame allocation must reserve enough headroom for LLC and link-layer headers. Primitive metadata stored in skb control areas must not conflict with SAP or connection event metadata. TEST and XID builders must handle skb ownership and payload copying consistently with the action code.

## Test/build signals
Build signals include successful linkage of SAP action implementations against these declarations. Runtime signals should cover LLC frame allocation for different PDU types and payload sizes, primitive saving, return-PDU handling, TEST response construction, XID response construction, and error handling when allocation or device state prevents send.
