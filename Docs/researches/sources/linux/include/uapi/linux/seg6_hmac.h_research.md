# Research: sources/linux/include/uapi/linux/seg6_hmac.h

## Purpose
`seg6_hmac.h` defines the SRv6 HMAC TLV format and algorithm identifiers used to authenticate segment routing headers.

## Important APIs/Data Structures
Constants define `SEG6_HMAC_SECRET_LEN` and `SEG6_HMAC_FIELD_LEN`. `struct sr6_tlv_hmac` embeds a generic SRv6 TLV header with reserved fields, an HMAC key ID, and the fixed HMAC field. The algorithm enum includes SHA-1 and SHA-256 identifiers.

## Control Flow
There is no executable flow. Packet construction appends an HMAC TLV using a configured key ID and algorithm; validation code locates the TLV, recomputes the digest over the SRH context, and compares it with the fixed field.

## Dependencies
The header depends on Linux fixed-width types and `linux/seg6.h` for the base TLV definition.

## Integration Points
Integration points include SRv6 packet validation, generic netlink HMAC key configuration, route/tunnel SRH construction, and packet inspection tools.

## Risks
Digest field length, key ID endianness, and TLV length must match the wire format. Algorithm negotiation and secret storage are security-sensitive. Implementations must avoid accepting packets with malformed or duplicate HMAC TLVs.

## Test/Build Signals
Signals include UAPI builds, HMAC TLV size checks, SHA-1/SHA-256 validation vectors, malformed TLV rejection, and SRv6 route tests requiring valid HMACs.

