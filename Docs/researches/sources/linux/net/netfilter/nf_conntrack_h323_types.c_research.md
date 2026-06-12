# Research: sources/linux/net/netfilter/nf_conntrack_h323_types.c

## Purpose
`nf_conntrack_h323_types.c` is generated ASN.1 metadata for the H.323 conntrack helper. It defines `static const struct field_t` tables that describe the PER-decoded structure of H.225/Q.931, H.245, and RAS messages used by the runtime helper in `nf_conntrack_h323_main.c`.

The file does not contain packet-processing policy. Its role is to tell the generic H.323 decoder which fields to decode into C structs, which fields to skip, and where nested sequences, choices, optionals, extensions, and stop points live.

## Important APIs/Data Structures
- The central data structure is `struct field_t`, populated with macros and flags such as `FNAME`, `SEQ`, `SEQOF`, `CHOICE`, `OCTSTR`, `INT`, `BOOL`, `DECODE`, `SKIP`, `STOP`, `OPT`, and `EXT`.
- `DECODE` entries map protocol fields into generated C structure offsets with `offsetof(...)`. These are the fields consumed by `nf_conntrack_h323_main.c`, such as transport addresses, H.245 control arrays, fast-start OpenLogicalChannel values, and RAS addresses.
- `SKIP` entries document protocol fields that are parsed for structural correctness but not stored for helper decisions.
- `STOP` entries mark message variants that terminate decoding because the conntrack helper has no policy need for their contents.
- Key tables include `_TransportAddress`, `_H245_TransportAddress`, `_OpenLogicalChannel`, `_OpenLogicalChannelAck`, `_H323_UU_PDU`, `_H323_UserInformation`, and `_RasMessage`.

## Control Flow
- There is no executable control flow in this file beyond static table initialization.
- Runtime control flow is indirect: decoder functions referenced by the helper, such as `DecodeQ931()`, `DecodeRasMessage()`, and `DecodeMultimediaSystemControlMessage()`, walk these tables to populate generated message structures.
- H.225/Q.931 decoding focuses on message bodies that can expose `h245Address`, `fastStart`, call-signaling addresses, and embedded H.245 control.
- H.245 decoding focuses on OpenLogicalChannel and OpenLogicalChannelAck channel parameters, especially media and control transport addresses.
- RAS decoding focuses on gatekeeper, registration, admission, location, and info response variants that contain RAS or call-signaling transport addresses.

## Dependencies
- The file depends on generated H.323 C struct and enum definitions and decoder macros that are included by the compilation unit using this generated table.
- It is tightly coupled to the helper's expectation logic because only fields marked `DECODE` are available to `nf_conntrack_h323_main.c`.
- It depends on protocol grammar stability for H.225, H.245, and RAS ASN.1 layouts.

## Integration Points
- `nf_conntrack_h323_main.c` consumes decoded structures populated through these tables rather than manually parsing ASN.1.
- NAT rewriting needs accurate byte offsets stored by decoded address fields, because NAT hook callbacks rewrite payload addresses in the original packet data.
- The `_RasMessage` choice table determines which RAS messages are decoded enough for helper processing and which are ignored with `STOP`.
- Fast-start and H.245 tunneling integration relies on `_H323_UU_PDU` exposing `h245Control` and message-body-specific `fastStart` arrays.

## Risks
- This file is generated; manual edits can easily desynchronize field offsets, option flags, or choice indexes from the generated C types and decoder expectations.
- If a field needed by helper policy is marked `SKIP` or `STOP`, the runtime helper will silently lack data needed to create expectations or rewrite NAT payloads.
- If ASN.1 extension handling is wrong, newer H.323 endpoints may produce messages that decode as out-of-range or out-of-bound and are then accepted without helper action.
- Address fields are decoded as byte offsets into packet data; incorrect offsets can cause wrong address extraction or unsafe NAT rewrite decisions.
- The volume of tables makes review difficult, so changes should be generated reproducibly and tested against real H.323 traces.

## Test/Build Signals
- Build success requires all `offsetof()` targets and enum constants to match the generated H.323 header declarations.
- Runtime decode errors in `nf_conntrack_h323_main.c` debug logs (`out of bound` or `out of range`) are important signals for broken table definitions.
- Functional tests should include Q.931 setup/connect/facility/progress, H.245 open logical channels, fast-start channels, and RAS registration/admission/location messages to prove required `DECODE` fields are populated.
- NAT tests are especially sensitive because rewritten H.225/H.245 transport addresses rely on the decoded field offsets in these tables.
