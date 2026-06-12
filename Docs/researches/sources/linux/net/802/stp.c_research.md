# Research: sources/linux/net/802/stp.c

## Purpose
This file implements the LLC SAP demultiplexer used by STP-style protocols and GARP group addresses.

## Important APIs/data structures
- `stp_proto` stores the default STP protocol receiver under RCU.
- `garp_protos[]` stores protocol receivers for group address suffixes `0x20` through `0x2f`.
- `sap` is the LLC SAP for `LLC_SAP_BSPAN`.
- `stp_proto_register()` and `stp_proto_unregister()` are exported.
- `stp_pdu_rcv()` validates LLC BPDU headers and dispatches to the selected `struct stp_proto`.

## Control flow
The first protocol registration opens the LLC SAP. Protocols with a zero group address register as the default STP receiver; protocols with a group address register in the GARP address range indexed by the last byte. Received LLC frames are checked for BPDU DSAP/SSAP/control values, then dispatched to either the indexed GARP receiver or the default STP receiver. Unregister clears the RCU pointer, waits for readers, and closes the LLC SAP when the last protocol leaves.

## Dependencies
The code depends on LLC headers, Ethernet helpers, RCU, mutex locking, skb freeing, and `net/stp.h` protocol structures.

## Integration points
`garp.c` registers its application protocol through this demux. Bridge/STP-style users can register a zero-address `stp_proto`. LLC owns the receive callback invocation.

## Risks
The GARP address range has fixed indexing and assumes valid group addresses. Invalid LLC headers or unmatched protocols drop skbs. Register/unregister counts must remain balanced or the LLC SAP can leak or be closed too early.

## Test/build signals
Build requires `CONFIG_STP` and LLC. Runtime tests should cover first/last registration, dispatch to default STP, dispatch to GARP address entries, invalid PDU drops, and unregister synchronization.
