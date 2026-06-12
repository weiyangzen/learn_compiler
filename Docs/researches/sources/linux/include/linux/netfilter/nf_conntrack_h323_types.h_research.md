# Research: sources/linux/include/linux/netfilter/nf_conntrack_h323_types.h

## Purpose
`nf_conntrack_h323_types.h` is a generated C representation of the subset of H.323 ASN.1 types needed by the netfilter H.323 conntrack and NAT helpers. It provides typed containers for decoded H.225, H.245, Q.931 user information, and RAS messages.

## Important APIs/Data Structures
- Address containers include `TransportAddress`, `TransportAddress_ipAddress`, `TransportAddress_ip6Address`, `UnicastAddress`, and `H245_TransportAddress`.
- Media/channel structures include `DataProtocolCapability`, `DataApplicationCapability`, `DataType`, `H2250LogicalChannelParameters`, `OpenLogicalChannel`, and `OpenLogicalChannelAck`.
- Q.931/H.225 user-to-user structures include `Setup_UUIE`, `CallProceeding_UUIE`, `Connect_UUIE`, `Alerting_UUIE`, `Facility_UUIE`, `Progress_UUIE`, `H323_UU_PDU`, and `H323_UserInformation`.
- H.245 control structures include `RequestMessage`, `ResponseMessage`, and `MultimediaSystemControlMessage`.
- RAS structures include gatekeeper, registration, unregistration, admission, location, and info request/confirm/response types, all gathered under `RasMessage`.
- Option bitfields indicate which optional ASN.1 fields were present; choice enums identify the active union member.

## Control Flow
This header has no functions. Decoder code fills these structures from packet payloads, setting `choice` fields and option bitmasks before populating the relevant union members. H.323 conntrack then walks the decoded tree according to choices and option flags to find embedded transport addresses and media channel descriptions.

## Dependencies
The file is self-contained C type definition output and has no includes of its own. It is included by `nf_conntrack_h323_asn1.h` and then by `nf_conntrack_h323.h`.

## Integration Points
The generated types are the shared schema between the H.323 ASN.1 decoders and H.323 conntrack/NAT logic. NAT hook functions receive pointers to `TransportAddress` or `H245_TransportAddress` instances from this schema when rewriting embedded addresses and ports.

## Risks
Because this is generated protocol schema, manual edits can desynchronize the decoder and users. Fixed-size arrays limit decoded content, including 30 fast-start `OpenLogicalChannel` items, four tunneled H.245 control messages, and ten address entries in several RAS address lists. Choice and option fields must be checked before reading union members or optional fields.

## Test/Build Signals
Build H.323 decoder and helper code after any schema change. Runtime tests should decode representative setup/connect/facility/progress messages, H.245 open logical channel and ack messages, and RAS registration/admission/location messages. Fuzzing malformed choices and overlong sequences is a useful safety signal.
